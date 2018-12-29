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
# our tiller user must be able look at configmaps
oc create role configmapper --verb=create,get,list,watch --resource=configmaps -n tiller-namespace
oc adm policy add-role-to-user configmapper system:serviceaccount:tiller-namespace:tiller --role-namespace=tiller-namespace -n tiller-namespace
# in a real-world setup I wouldn't grant Tiller cluster admin I would grant it edit other projects
oc adm policy add-cluster-role-to-user cluster-admin -z tiller
# our regular developer user must be able to see tiller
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
