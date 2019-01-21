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

## Build Permissions

```
export USER="system:serviceaccount:env-build:sa-ocd-env-build"
export ENV_TO=env-build
export ENV_FROM=env-build
export ENV_TO_SHORT=build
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