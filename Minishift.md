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
oc create role buildisreader --verb=get,list,watch --resource=imagestreams.image.openshift.io
oc create role builditreader --verb=get,list,watch --resource=imagestreamtags.image.openshift.io  -n env-build

#oc create role imagestreamcreate --verb=create,update --resource=imagestreams.image.openshift.io -n env-build



#oc adm policy add-role-to-user imagestreamtagger $USER --role-namespace=env-staging -n env-staging
#oc adm policy add-role-to-user secretreadersstaging $USER --role-namespace=env-staging -n env-staging
```

## Staging Permissions

General permissions:

```
# TODO postfix the name with the env to avoid overwriting them
oc create role imagestreamcreate --verb=create,update --resource=imagestreams.image.openshift.io -n env-staging
oc create role imagestreamreader --verb=get,list,patch,watch --resource=imagestreams.image.openshift.io -n env-staging
oc create role imagestreamreader --verb=get,list,patch,watch --resource=imagestreams.image.openshift.io -n env-build
oc create role imagestreamtagger  --verb=create,get,list,patch,update,watch --resource=imagestreamtags -n env-staging
oc create role secretreadersstaging  --verb=get,list,watch --resource=secrets -n env-staging
```

Service account permission:

```
export USER="system:serviceaccount:env-staging:sa-ocd-environment-webhook"
oc policy add-role-to-group system:image-puller $USER -n env-build

oc adm policy add-role-to-user buildisreader $USER --role-namespace=env-build -n env-build
oc adm policy add-role-to-user builditreader $USER --role-namespace=env-build -n env-build

oc adm policy add-role-to-user imagestreamcreate $USER --role-namespace=env-staging -n env-staging
oc adm policy add-role-to-user imagestreamreader $USER --role-namespace=env-staging -n env-staging


oc adm policy add-role-to-user podreader $USER --role-namespace=tiller-namespace -n tiller-namespace
oc adm policy add-role-to-user portforward $USER --role-namespace=tiller-namespace -n tiller-namespace

```

## Live Permissions

```
export USER="system:serviceaccount:env-live:sa-ocd-environment-webhook"

oc create role imagestreamreader --verb=get,list,watch --resource=imagestreams.image.openshift.io
oc policy add-role-to-user imagestreamreader $USER --role-namespace=env-build -n env-build
oc policy add-role-to-user imagestreamreader $USER --role-namespace=env-live -n env-live

oc create role imagestreamtagreader --verb=get,list,watch --resource=imagestreamtags.image.openshift.io
oc policy add-role-to-user imagestreamtagreader $USER --role-namespace=env-build -n env-build
oc policy add-role-to-user imagestreamtagreader $USER --role-namespace=env-live -n env-live

oc create role imagestreamwrite --verb=create,update,patch --resource=imagestreams.image.openshift.io
oc policy add-role-to-user imagestreamwrite $USER --role-namespace=env-live -n env-live

oc create role imagestreamtagwrite --verb=create,update,patch --resource=imagestreams.image.openshift.io
oc policy add-role-to-user imagestreamtagwrite $USER --role-namespace=env-live -n env-live

oc policy add-role-to-user system:image-puller $USER -n env-build

-----


oc policy add-role-to-user imagestreamreader $USER -n env-live

oc create role imagestreamtagreader --verb=get,list,watch --resource=imagestreamtags.image.openshift.io
oc policy add-role-to-user imagestreamtagreader $USER -n env-build
oc policy add-role-to-user imagestreamtagreader $USER -n env-live



oc policy add-role-to-user system:image-puller $USER -n env-build

oc adm policy add-role-to-user buildisreader $USER --role-namespace=env-live -n env-live

oc create role imagestreamcreatelive --verb=create,update --resource=imagestreams.image.openshift.io -n env-live
oc create role imagestreamreaderlive --verb=get,list,patch,watch --resource=imagestreams.image.openshift.io -n env-live
oc create role imagestreamtaggerlive  --verb=create,get,list,patch,update,watch --resource=imagestreamtags -n env-live

oc adm policy add-role-to-user imagestreamtagger $USER --role-namespace=env-live -n env-live
oc adm policy add-role-to-user secretreadersstaging $USER --role-namespace=env-live -n env-live

oc adm policy add-role-to-user imagestreamreader $USER --role-namespace=env-build -n env-build
oc adm policy add-role-to-user imagestreamreaderlive $USER --role-namespace=env-live -n env-live
oc adm policy add-role-to-user imagestreamcreatelive $USER --role-namespace=env-live -n env-live
oc adm policy add-role-to-user imagestreamtaggerlive $USER --role-namespace=env-live -n env-live
oc adm policy add-role-to-user podreader $USER --role-namespace=tiller-namespace -n tiller-namespace
oc adm policy add-role-to-user portforward $USER --role-namespace=tiller-namespace -n tiller-namespace
```