### Minishift on MacOS

Note that Safari doesn't like the minishift ssl cert you will have to use Chrome to run the web console. 

```
brew cask install minishift
brew install kubernetes-helm
minishift start --vm-driver virtualbox --cpus 2 --memory 8GB --disk-size 100GB --profile helm211 --openshift-version v3.11.0
eval $(minishift oc-env)
minishift addon apply admin-user
# note this isn’t the system admin user you are told about!
oc login -u admin -p admin
oc new-project tiller-namespace
oc create sa tiller
# in a real-world setup I wouldn't grant Tiller cluster admin I would grant it edit other projects
oc adm policy add-cluster-role-to-user cluster-admin -z tiller
# our regular developer user must be able to see teller
oc create role podreader --verb=get,list,watch --resource=pod -n tiller-namespace
oc adm policy add-role-to-user podreader developer --role-namespace=tiller-namespace -n tiller-namespace
# our regular developer user must be able to communicate with tiller
oc create role portforward --verb=create,get,list,watch --resource=pods/portforward -n tiller-namespace
oc adm policy add-role-to-user portforward developer --role-namespace=tiller-namespace -n tiller-namespace
# install tiller
helm init --service-account tiller --tiller-namespace tiller-namespace
export TILLER_NAMESPACE=tiller-namespace
oc logout
oc login -u developer -p developer
```

## Gitea

We need to fire git webhooks at minishift. This won't work from github.com without opening up ports to the internet. Instead, you can follow the instructions on this wiki to install Gitea in minishift. You will also want to create a personal access token so that you can use http git urls with the access token so that you don't need to provide credentials to read/write the code e.g.: `http://access-token@gitea-gitea.192.168.99.101.nip.io/username/env-env.git`

Clone the demo app at [simbo1905/react-redux-realworld-example-app](https://github.com/simbo1905/react-redux-realworld-example-app). Create an empty Gitea repo on minishift called `react-redux-realworld-example-app` and push the code into it: 

```
git remote add minishift http://<personal-access-token>@<gitea-url.<your-ip>.nip.io/your/react-redux-realworld-example-app
git push minishift master
```

Clone the demo config repo at [ocd-scm/ocd-demo-env-build](https://github.com/ocd-scm/ocd-demo-env-build). Create an empty Gitea repo on minishift called `env-eng` and push the demo config into it: 

```
git remote add minishift http://<personal-access-token>@<gitea-url.<your-ip>.nip.io/your/env-eng
git push minishift master
```

Edit the config file `./realworld-react-redux/envvars` to point to your gitea copy of the demo code, commit and push it up to gitea.  

## Initialize The Engineering Environment

Create the oc project and load the passphrase for the GPG private key that is in the demo configuration: 

```
oc new-project your-eng
oc create -f - <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: openshift-passphrase
stringData:
  passphrase: 026Kwzeu+8OyC6VyfWJM
EOF
```

Run the wizard to install the `ocd-environment` webhook into minishift giving it the gitea repo URL of the demo config (including your personal access token) and using the defaults for the rest:

```
pushd /tmp && oc project your-eng && curl -L https://github.com/ocd-scm/ocd-environment-webhook/archive/v0.3.0.tar.gz | tar zxf - \
&& cd ocd-environment-webhook-0.3.0 \
&& ./wizard.sh && popd
``` 

Check that it has successfully deployed the release which would look something like: 

```
$ helm list --namespace=$(oc project --short)
NAME                    REVISION        UPDATED                         STATUS          CHART                           APP VERSION     NAMESPACE
your-eng-ocd-webhook    2               Sun Jan 20 01:50:22 2019        DEPLOYED        ocd-environment-webhook-1.0.0                   your-eng
```

Now we need to grant permissions to the service account that the webhook is running for it to alter the environment. This includes installing charts via tiller and manipulating imagestreams: 

```
oc login -u admin -p admin
oc project your-eng
export USER="system:serviceaccount:$(oc project --short):sa-ocd-$(oc project --short)"
export ENV_TO=$(oc project --short)
export ENV_FROM=$(oc project --short)
export ENV_TO_SHORT=eng
export TILLER_NAMESPACE=tiller-namespace

oc policy add-role-to-group system:image-puller $USER -n $ENV_FROM

oc create role imagestreamreader$ENV_TO_SHORT --verb=get,list,watch --resource=imagestreams.image.openshift.io -n $ENV_TO
oc create role imagestreamtagreader$ENV_TO_SHORT --verb=get,list,watch --resource=imagestreamtags.image.openshift.io -n $ENV_TO
oc create role imagestreamwrite$ENV_TO_SHORT --verb=create,update,patch --resource=imagestreams.image.openshift.io -n $ENV_TO
oc create role imagestreamtagwrite$ENV_TO_SHORT --verb=create,update,patch --resource=imagestreams.image.openshift.io -n $ENV_TO
oc create role secretreader$ENV_TO_SHORT --verb=get,list,watch --resource=secrets -n $ENV_TO

oc policy add-role-to-user imagestreamreader$ENV_TO_SHORT $USER --role-namespace=$ENV_TO -n $ENV_TO
oc policy add-role-to-user imagestreamtagreader$ENV_TO_SHORT $USER --role-namespace=$ENV_TO -n $ENV_TO
oc policy add-role-to-user imagestreamwrite$ENV_TO_SHORT $USER --role-namespace=$ENV_TO -n $ENV_TO
oc policy add-role-to-user imagestreamtagwrite$ENV_TO_SHORT $USER --role-namespace=$ENV_TO -n $ENV_TO
oc policy add-role-to-user secretreader$ENV_TO_SHORT $USER --role-namespace=$ENV_TO -n $ENV_TO

oc adm policy add-role-to-user podreader $USER --role-namespace=$TILLER_NAMESPACE -n $TILLER_NAMESPACE
oc adm policy add-role-to-user portforward $USER --role-namespace=$TILLER_NAMESPACE -n $TILLER_NAMESPACE

oc create role dcreader$ENV_TO_SHORT --verb=get,list,watch --resource=deploymentconfigs.apps.openshift.io -n $ENV_TO
oc policy add-role-to-user dcreader$ENV_TO_SHORT $USER --role-namespace=$ENV_TO -n $ENV_TO

oc create role rcreader$ENV_TO_SHORT --verb=get,list,watch --resource=replicationcontrollers -n $ENV_TO
oc policy add-role-to-user rcreader$ENV_TO_SHORT $USER --role-namespace=$ENV_TO -n $ENV_TO

oc create role isiwriter$ENV_TO_SHORT --verb=create,update,patch --resource=imagestreamimports.image.openshift.io -n $ENV_TO
oc policy add-role-to-user isiwriter$ENV_TO_SHORT $USER --role-namespace=$ENV_TO -n $ENV_TO

oc create role dcwriter$ENV_TO_SHORT --verb=create,update,patch --resource=deploymentconfigs.apps.openshift.io -n $ENV_TO
oc policy add-role-to-user dcwriter$ENV_TO_SHORT $USER --role-namespace=$ENV_TO -n $ENV_TO
```

Next setup a webhook on Gitea to hit the oc-environment-webhook supplying the secret. We can see the host/port of the webhook with:

```
$ oc get route ocd-environment
NAME              HOST/PORT                                        PATH      SERVICES                  PORT      TERMINATION   WILDCARD
ocd-environment   ocd-environment-your-eng.192.168.99.101.nip.io             ocd-environment-webhook   <all>                   None
```

We can set up the gitea webhook of type `application-json` to push all events to the URL of the ocd-environment webhook that we can generate with: 

```
oc get route ocd-environment | awk 'NR>1{print "http://" $2 "/hooks/ocd-builder"}'
```

You can see the webhook secret with: 

```
oc describe dc ocd-environment-webhook | grep WEBHOOK_SECRET
```

If you fire the webhook by pushing to the gitea repo you should see in the logs of the webhook that it generates the build webhook for the realworld demo app:

```
helm list --namespace=$(oc project --short)
NAME                                    REVISION        UPDATED                         STATUS          CHART                           APP VERSION     NAMESPACE
your-eng-ocd-webhook                    1               Sun Jan 20 03:05:00 2019        DEPLOYED        ocd-environment-webhook-1.0.0                   your-eng
your-eng-realworld-react-redux          1               Sun Jan 20 03:05:31 2019        DEPLOYED        ocd-builder-1.0.0                               your-eng
your-eng-realworld-react-redux-webhook  1               Sun Jan 20 03:05:31 2019        DEPLOYED        ocd-builder-webhook-1.0.0                       your-eng
```

Next, we mount the `sa-build-webhook-realworld` service account secret into the deployment configuration of the build webhook:

```
MOUNTABLE_SECRETS='Mountable secrets:'
SECRET_NAME=$(oc describe sa sa-build-webhook-realworld | sed $(printf 's/./&,/%s' ${#MOUNTABLE_SECRETS}) | awk  'BEGIN{FS=OFS=","} {if ($1 ~ /^[ \t]*$/) $1=ch; else ch=$1} 1'  | grep "$MOUNTABLE_SECRETS" | sed 's/[, ]*//g' | awk -F':' '{print $2}' | grep -v docker | grep token)
oc set volume dc/webhook-realworld --add --name=sa-secret-volume --mount-path=/sa-secret-volume --secret-name=$SECRET_NAME
```

We now need to permission the service account created with this to be able to patch the demo app build config:

```
oc project your-eng
export ENV_TO=$(oc project --short)
export ENV_FROM=$(oc project --short)
export ENV_TO_SHORT=eng

oc create role bcreader$ENV_TO_SHORT --verb=get --resource=buildconfigs.build.openshift.io -n $ENV_TO
oc create role bcpatch$ENV_TO_SHORT --verb=patch --resource=buildconfigs.build.openshift.io -n $ENV_TO
oc create role bi$ENV_TO_SHORT --verb=create --resource="buildconfigs.build.openshift.io/instantiate" -n $ENV_TO

export USER="system:serviceaccount:$(oc project --short):sa-build-webhook-realworld"
oc policy add-role-to-user bcreader$ENV_TO_SHORT $USER --role-namespace=$ENV_TO -n $ENV_TO
oc policy add-role-to-user bcpatch$ENV_TO_SHORT $USER --role-namespace=$ENV_TO -n $ENV_TO
oc policy add-role-to-user bi$ENV_TO_SHORT $USER --role-namespace=$ENV_TO -n $ENV_TO

```

Next, we mound the `sa-tag-realworld` service account secret into the tagger build:

```
MOUNTABLE_SECRETS='Mountable secrets:'
SECRET_NAME=$(oc describe sa sa-tag-realworld | sed $(printf 's/./&,/%s' ${#MOUNTABLE_SECRETS}) | awk  'BEGIN{FS=OFS=","} {if ($1 ~ /^[ \t]*$/) $1=ch; else ch=$1} 1'  | grep "$MOUNTABLE_SECRETS" | sed 's/[, ]*//g' | awk -F':' '{print $2}' | grep -v docker | grep token)
oc patch -n your-eng bc/tag-realworld -p "$(
cat <<EOF
{
    "spec": {
        "source": {
            "secrets": [
                {
                    "secret": {
                        "name": "$SECRET_NAME"
                    },
                    "destinationDir": "/sa-secret-volume"
                }
            ]
        }
    }
}
EOF
)"
```

Next, we need to permit the service account to be able to tag the built image:

```
oc project your-eng
export ENV_TO=$(oc project --short)
export ENV_FROM=$(oc project --short)
export ENV_TO_SHORT=eng
export USER="system:serviceaccount:$(oc project --short):sa-tag-realworld"
oc policy add-role-to-user imagestreamreader$ENV_TO_SHORT $USER --role-namespace=$ENV_TO -n $ENV_TO
oc policy add-role-to-user imagestreamtagreader$ENV_TO_SHORT $USER --role-namespace=$ENV_TO -n $ENV_TO
oc policy add-role-to-user imagestreamtagwrite$ENV_TO_SHORT $USER --role-namespace=$ENV_TO -n $ENV_TO
```

Now we can create a webhook on the gitea demo code repo of type 'application/json' for events 'releases' with the URL shown by: 

```
oc get route webhook-realworld-react-redux | awk 'NR>1{print "http://" $2 "/hooks/ocd-builder"}'
```

and with the secret shown by: 

```
oc describe dc webhook-realworld-react-redux | grep WEBHOOK_SECRET
```

Now on the gitea web ui go to 'release' create a new release of the demo code starting with 'v' such as 'v0.0.1'. 

## Staging Permissions

Service account permission:

```
export USER="system:serviceaccount:env-staging:sa-ocd-env-staging"
export ENV_FROM=env-build
export ENV_TO=env-staging
export ENV_TO_SHORT=staging
export TILLER_NAMESPACE=tiller-namespace

oc policy add-role-to-group system:image-puller $USER -n $ENV_FROM

oc create role imagestreamreader$ENV_TO_SHORT --verb=get,list,watch --resource=imagestreams.image.openshift.io -n $ENV_TO
oc create role imagestreamtagreader$ENV_TO_SHORT --verb=get,list,watch --resource=imagestreamtags.image.openshift.io -n $ENV_TO
oc create role imagestreamwrite$ENV_TO_SHORT --verb=create,update,patch --resource=imagestreams.image.openshift.io -n $ENV_TO
oc create role imagestreamtagwrite$ENV_TO_SHORT --verb=create,update,patch --resource=imagestreams.image.openshift.io -n $ENV_TO
oc create role secretreader$ENV_TO_SHORT --verb=get,list,watch --resource=secrets -n $ENV_TO

oc policy add-role-to-user imagestreamreader$ENV_TO_SHORT $USER --role-namespace=$ENV_TO -n $ENV_TO
oc policy add-role-to-user imagestreamtagreader$ENV_TO_SHORT $USER --role-namespace=$ENV_TO -n $ENV_TO
oc policy add-role-to-user imagestreamwrite$ENV_TO_SHORT $USER --role-namespace=$ENV_TO -n $ENV_TO
oc policy add-role-to-user imagestreamtagwrite$ENV_TO_SHORT $USER --role-namespace=$ENV_TO -n $ENV_TO
oc policy add-role-to-user secretreader$ENV_TO_SHORT $USER --role-namespace=$ENV_TO -n $ENV_TO

oc policy add-role-to-user imagestreamreader $USER --role-namespace=ENV_FROM -n ENV_FROM
oc policy add-role-to-user imagestreamtagreader $USER --role-namespace=ENV_FROM -n ENV_FROM

oc adm policy add-role-to-user podreader $USER --role-namespace=$TILLER_NAMESPACE -n $TILLER_NAMESPACE
oc adm policy add-role-to-user portforward $USER --role-namespace=$TILLER_NAMESPACE -n $TILLER_NAMESPACE
```

## Live Permissions

```
export USER="system:serviceaccount:env-live:sa-ocd-env-live"
export ENV_FROM=env-build
export ENV_TO=env-live
export ENV_TO_SHORT=live
export TILLER_NAMESPACE=tiller-namespace

oc policy add-role-to-group system:image-puller $USER -n $ENV_FROM

oc create role imagestreamreader$ENV_TO_SHORT --verb=get,list,watch --resource=imagestreams.image.openshift.io -n $ENV_TO
oc create role imagestreamtagreader$ENV_TO_SHORT --verb=get,list,watch --resource=imagestreamtags.image.openshift.io -n $ENV_TO
oc create role imagestreamwrite$ENV_TO_SHORT --verb=create,update,patch --resource=imagestreams.image.openshift.io -n $ENV_TO
oc create role imagestreamtagwrite$ENV_TO_SHORT --verb=create,update,patch --resource=imagestreams.image.openshift.io -n $ENV_TO
oc create role secretreader$ENV_TO_SHORT --verb=get,list,watch --resource=secrets -n $ENV_TO

oc policy add-role-to-user imagestreamreader$ENV_TO_SHORT $USER --role-namespace=$ENV_TO -n $ENV_TO
oc policy add-role-to-user imagestreamtagreader$ENV_TO_SHORT $USER --role-namespace=$ENV_TO -n $ENV_TO
oc policy add-role-to-user imagestreamwrite$ENV_TO_SHORT $USER --role-namespace=$ENV_TO -n $ENV_TO
oc policy add-role-to-user imagestreamtagwrite$ENV_TO_SHORT $USER --role-namespace=$ENV_TO -n $ENV_TO
oc policy add-role-to-user secretreader$ENV_TO_SHORT $USER --role-namespace=$ENV_TO -n $ENV_TO

oc policy add-role-to-user imagestreamreader $USER --role-namespace=ENV_FROM -n ENV_FROM
oc policy add-role-to-user imagestreamtagreader $USER --role-namespace=ENV_FROM -n ENV_FROM

oc adm policy add-role-to-user podreader $USER --role-namespace=$TILLER_NAMESPACE -n $TILLER_NAMESPACE
oc adm policy add-role-to-user portforward $USER --role-namespace=$TILLER_NAMESPACE -n $TILLER_NAMESPACE
```