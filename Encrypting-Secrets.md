We recommend encrypting secrets withing git using [git-secret](http://git-secret.io) which is shell wrapper that uses GPG. Note that when you are using `git secret` everyone needs to be using versions of GPG that can share the same private key ring stored in git.  

In order to have OCD decrypt secrets using GPG we need it to have its own GPG public and private key. The public key is stored in the git repo by `git secret`. The private key we store in a Kubernetes secret. Generate a key pair for OCD deployment tools without a passphrase: 

`gpg --full-generate-key`

We don't set a passphrase as importing keys with a passphrase in docker is a pain. Rather we will gpg symmetrically encrypt it below. 

Now you need to export both the public and private key using the email you gave to the above command:

```
gpg --export -a ocd.test@local.host > ocd-public.key
gpg --export-secret-key -a ocd.test@local.host > ocd-private.key
```

In the repo you want to encrypt secrets lets say your file sensitive file is "database.password" we can encrypt it with git secret.  

```
echo database.password >> .gitignore
git add .gitignore
git secret init
# you should also git secret tell yourself as well as OCD!
git secret tell ocd.test@local.host
git secret add database.password
git secret hide
git secret add database.password.secret .gitsecret/*
git commit 
```

You can now add the gpg keys of other team members and have them maintain reveal/edit/hide the credentials. 

Now we need OCD to be able to decrypt use the generated private key to decrypt the secrets. First lets symmetrically encrypt the private key into the repo: 

```
echo ocd-private.key >> .gitignore
echo passphrase >> .gitignore
git add .gitignore
base64 < /dev/urandom | head -c 20 > passphrase
gpg --pinentry-mode loopback --symmetric --passphrase-file passphrase ocd-private.key
git add ocd-private.key.gpg
git commit -m "ocd-private.key.gpg"
```

The final thing that we need to do is push the passphrase into openshift. We are not going to do that via git we need to do it directly as this is the master key for openshift to decrypt secrets in git: 

```
# save this to /tmp/secret
passphrase=$(<passphrase) envsubst <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: openshift-passphrase
stringData:
  passphrase: ${passphrase}
EOF
# run it into openshift
oc create -f /tmp/secret
rm /tmp/secret
```