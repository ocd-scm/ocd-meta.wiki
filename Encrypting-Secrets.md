We recommend encrypting secrets withing git using [git-secret](http://git-secret.io) which is shell wrapper that uses GPG. Note that when you are using `git secret` everyone needs to be using versions of GPG that can share the same key ring stored in git. This typically means using the same major.minor number version of GPG. If it’s not possible for everyone to use the same GPG version they can run a docker container with a matching GPG version. The following instructions are tested with GPG 2.2 that is used by OCD. This means that everyone that wants to update the secrets within git should run GPG 2.2 else run use the [ncpierson/git-secret](https://github.com/ncpierson/git-secret) container to hide or reveal the secrets. 

In order to have OCD decrypt secrets with GPG we first need it to have its own GPG public and private key. The private key needs to be secured with a strong passphrase. The public key is implicitly stored in the git repo by the command `git secret tell`. The private key we explicitly store in git which is safe as long as we use a strong passphrase. The passphrase we store directly within a Kubernetes secret. 

First, let's generate a strong passphrase to protect the private key. As we are being git driven we do this inside our environment repo:

```# ensure that we don't accidentally publish the passphrase to the key
echo passphrase >> .gitignore
git add .gitignore
git commit -m "ignore passphrase"
# generate a random passphrase
base64 < /dev/urandom | head -c 20 > passphrase
# print it out
echo $(<passphrase)
```

Now generate a key pair for OCD deployment tools using that passphrase using the cli wizard: 

`gpg --full-generate-key`

Now you need can export both the public and private key using the email you provided to the wizard. In the rest of this document, we will assume that is `ocd.test@local.host` but you should use something recognisable to your team as being the OCD system so that they understand why it can decrypt your secrets:

```
mkdir gpg
gpg --export -a ocd.test@local.host > gpg/ocd-public.key && git add gpg/ocd-public.key
gpg --export-secret-key -a ocd.test@local.host > gpg/ocd-private.key && git add gpg/ocd-private.key
git commit
```

Now let's say your sensitive file is "database.password" that you want to protect with git secret: 

```
# one time init - here you should tell yourself the secrets so use your GPG email address
git secret init
git secret tell you@your-gpg.id
# now also tell OCD the secret using the email address of its key
git secret tell ocd.test@local.host
# only ignored files can be added to git secret to prevent accidental publication
echo database.password >> .gitignore
git add .gitignore
# add the database password to git secret manifest
git secret add database.password
# actually encrypt the file. this implicitly stores the public key under folder .gitsecret
git secret hide
# git add the encrypted file and the git secret store
git secret add database.password.secret .gitsecret/*
# and we are done
git commit 
```

It is a good idea to repeat the "git secret tell" to share secret access with other team members who's GPG public key you have imported with `gpg --import public.key`. They can then reveal/hide the credentials to be able to update the secret information. 

You should now test whether the OCD container image can use the passphase to import the private key:

```
# run docker
docker run -it -e passphrase=$(<passphrase) -v $(pwd):$(pwd) -w $(pwd) simonmassey/ocd-environment-webhook:latest /bin/bash
# import the secret key from $(pwd) in host
echo "$passphrase" | gpg --pinentry loopback --import --passphrase-fd 0 gpg/ocd-private.key
# check that the key was imported
gpg --list-secret-keys
```

The import command should report "secret keys imported: 1" and the list secret keys command should show that gpg keyring holds the imported private key. If not check for cut-and-paste errors that the passphrase of the key doesn't match the text file on disk. 

Now we need to push the passphrase into a k8s secret so that the OCD image can use it: 

```
# see https://superuser.com/a/1379872/285325
(passphrase=$(<passphrase); oc create -f - <<"EOF"
apiVersion: v1
kind: Secret
metadata:
  name: openshift-passphrase
stringData:
  passphrase: ${passphrase}
EOF
)
```

You might also want to encrypt the passphrase and store it with git secret so that you have a backup:

```
# this won’t work unless it is named in .gitignore
git secret add passphrase 
git secret hide
git add passphrase.secret .gitsecret/*
git commit
```