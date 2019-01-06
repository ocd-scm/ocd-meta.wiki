## OpenShift Online Pro Security

Create different accounts with minimal privileges to perform automation. To do this sign-up for multiple free accounts and add those free accounts as collaborators to your main openshift online pro project. Then grant each account just enough permission to run the OCD scripts. **STOP PRESS!** For v1.0 go-live we are looking to [upgrade to multiple template generated service accounts](https://github.com/ocd-scm/ocd-environment-webhook/issues/10).  

We recommend a project for Helm Tiller, a project for all your builds, and then a project for each environment (e.g. staging and live). There is no place like live for testing but having a staging environment lets you perfect your automation. 

Below is a set of scripts that we run:  

```
#!/bin/bash

# Permissions needed to perform tagged container builds  

oc create role buildpatch --verb=patch --resource=buildconfigs.build.openshift.io  -n $PROJECT
oc adm policy add-role-to-user buildpatch $LOGIN --role-namespace=$PROJECT -n $PROJECT

oc create role buildinstantiate --verb=create --resource=buildconfigs.build.openshift.io/instantiate  -n $PROJECT
oc adm policy add-role-to-user buildinstantiate $LOGIN --role-namespace=$PROJECT -n $PROJECT
```

```
#!/bin/bash

# Permissions needed to run helm against tiller. Note the user also needs permissions in the projects that helm will update

oc create role podreader --verb=get,list,watch --resource=pod -n $TILLER_PROJECT
oc adm policy add-role-to-user podreader $LOGIN --role-namespace=helm-tiller -n  $TILLER_PROJECT

oc create role portforwarder --verb=create,get,list,watch --resource=pods/portforward  -n $TILLER_PROJECT
oc adm policy add-role-to-user portforwarder $LOGIN --role-namespace=helm-tiller -n $TILLER_PROJECT
```