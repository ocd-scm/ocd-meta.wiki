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

Service account permission:

```
export USER="system:serviceaccount:env-staging:sa-ocd-env-staging"
oc policy add-role-to-group system:image-puller $USER -n env-build

oc create role imagestreamreaderstaging --verb=get,list,watch --resource=imagestreams.image.openshift.io -n env-staging
oc create role imagestreamtagreaderstaging --verb=get,list,watch --resource=imagestreamtags.image.openshift.io -n env-staging
oc create role imagestreamwritestaging --verb=create,update,patch --resource=imagestreams.image.openshift.io -n env-staging
oc create role imagestreamtagwritestaging --verb=create,update,patch --resource=imagestreams.image.openshift.io -n env-staging

oc policy add-role-to-user imagestreamreaderstaging $USER --role-namespace=env-staging -n env-staging
oc policy add-role-to-user imagestreamtagreaderstaging $USER --role-namespace=env-staging -n env-staging
oc policy add-role-to-user imagestreamwritestaging $USER --role-namespace=env-staging -n env-staging
oc policy add-role-to-user imagestreamtagwritestaging $USER --role-namespace=env-staging -n env-staging

#oc policy add-role-to-user imagestreamreader $USER --role-namespace=env-build -n env-build
#oc policy add-role-to-user imagestreamtagreader $USER --role-namespace=env-build -n env-build

#oc adm policy add-role-to-user podreader $USER --role-namespace=tiller-namespace -n tiller-namespace
#oc adm policy add-role-to-user portforward $USER --role-namespace=tiller-namespace -n tiller-namespace
```

## Live Permissions

```
export USER="system:serviceaccount:env-live:sa-ocd-env-live"
oc policy add-role-to-group system:image-puller $USER -n env-build

oc create role imagestreamreaderlive --verb=get,list,watch --resource=imagestreams.image.openshift.io -n env-live
oc create role imagestreamtagreaderlive --verb=get,list,watch --resource=imagestreamtags.image.openshift.io -n env-live
oc create role imagestreamwritelive --verb=create,update,patch --resource=imagestreams.image.openshift.io -n env-live
oc create role imagestreamtagwritelive --verb=create,update,patch --resource=imagestreams.image.openshift.io -n env-live

oc policy add-role-to-user imagestreamreaderlive $USER --role-namespace=env-live -n env-live
oc policy add-role-to-user imagestreamtagreaderlive $USER --role-namespace=env-liveg -n env-live
oc policy add-role-to-user imagestreamwritelive $USER --role-namespace=env-live -n env-live
oc policy add-role-to-user imagestreamtagwritelive $USER --role-namespace=env-live -n env-live

---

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
```