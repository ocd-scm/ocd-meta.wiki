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
# N.B: change this project in the next line to tiller-namespace since that is default used by Helmfile
oc new-project ocd
oc create sa tiller
# in a real-world setup I wouldn't grant Tiller cluster admin I would grant it edit other projects
oc adm policy add-cluster-role-to-user cluster-admin -z tiller
# our regular developer user must be able to see teller
oc create role podreader --verb=get,list,watch --resource=pod -n ocd
oc adm policy add-role-to-user podreader developer --role-namespace=ocd -n ocd
# our regular developer user must be able to communicate with tiller
oc create role portforward --verb=create,get,list,watch --resource=pods/portforward -n ocd
oc adm policy add-role-to-user portforward developer --role-namespace=ocd -n ocd
# install tiller
helm init --service-account tiller --tiller-namespace ocd
export TILLER_NAMESPACE=ocd
oc logout
oc login -u developer -p developer
```

 