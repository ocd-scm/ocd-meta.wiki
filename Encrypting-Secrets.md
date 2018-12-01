We recommend encrypting secrets withing git using [git-secret](http://git-secret.io) which is shell wrapper that uses GPG. Note that when you are using `git secret` everyone needs to be using versions of GPG that can share the same private key ring stored in git.  

In order to have OCD decrypt secrets using GPG we need it to have its own GPG public and private key. The public key is stored in the git repo by `git secret`. The private key we store in a Kubernetes secret. Generate a key pair for OCD deployment tools without a passphrase using the cli wizard: 

`gpg --full-generate-key`

We don't set a passphrase as importing keys with a passphrase in docker is a pain. Rather we will gpg symmetrically encrypt it below. 

Now you need to export both the public and private key using the email you provided:

```
gpg --export -a ocd.test@local.host > ocd-public.key
gpg --export-secret-key -a ocd.test@local.host > ocd-private.key
```

Now let's say your sensitive file is "database.password" we can encrypt it with git secret: 

```
# one time init
git secret init
# you should also git secret tell yourself as well as OCD!
git secret tell ocd.test@local.host
# only ignored files can be added to git secret to prevent accidental publication
echo database.password >> .gitignore
git add .gitignore
# add the database password to git secret manifest
git secret add database.password
# actually encrypte the file
git secret hide
# add the encryped file and the git secret store
git secret add database.password.secret .gitsecret/*
# and we are done
git commit 
```

You can now add the "git secret tell" other team members who's GPG public key you have imported with `gpg --import public.key` and have them also reveal/hide the credentials. 

Now we need OCD to be able to decrypt the secret files. OCD needs to load the private key. We will symmetrically encrypt the private key into the repo and load the symmetric key directly into k8s:  

```
# ensure that we don't accidentally publish the unprotected GPG private key
echo ocd-private.key >> .gitignore
´# ensure that we don't accidentally publish the passphrase to the key
echo passphrase >> .gitignore
git add .gitignore
# generate a random passphrase
base64 < /dev/urandom | head -c 20 > passphrase
# encrypt the key with the passphrase
gpg --pinentry-mode loopback --symmetric --passphrase-file passphrase ocd-private.key
# we will commit the encrypted key
git add ocd-private.key.gpg
# all done
git commit
```

The final thing that we need to do is push the passphrase directly into k8s: 

```
# see https://superuser.com/a/1379872/285325
(passphrase=$(<passphrase) oc create -f - <<"EOF"
apiVersion: v1
kind: Secret
metadata:
  name: openshift-passphrase
stringData:
  passphrase: ${passphrase}
EOF
)
```