# Gitea On MiniShift

To test git webhooks you can use Gitea installed using the approach at https://github.com/wkulhanek/docker-openshift-gitea i.e., 

```
# compute the minishift nip.io url that will point to your local minishift
PROJECT=$(oc project --short)
MINISHIFT_IP=$(oc project | sed 's/.*\/\([0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}\).*/\1/g')
GITEA_URL="http://gitea-${PROJECT}.${MINISHIFT_IP}.nip.io"
# run the template setting the route to the current local url
oc new-app -f https://raw.githubusercontent.com/wkulhanek/docker-openshift-gitea/master/openshift/gitea-persistent-template.yaml --param=HOSTNAME=${GITEA_URL}
```

That guesses the correct HOSTNAME as something like `http://gitea-ocd-builder.192.168.99.100.nip.io/`. If it guesses wrong simply run:

```
oc delete route/gitea
oc expose svc gitea
oc get routes
```

That will recreate the right default route URL that you can open in chrome. 