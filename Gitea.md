# Gitea On MiniShift

To test git webhooks you can use Gitea installed using the approach at https://github.com/wkulhanek/docker-openshift-gitea i.e., 

`oc new-app -f https://raw.githubusercontent.com/wkulhanek/docker-openshift-gitea/master/openshift/gitea-persistent-template.yaml --param=HOSTNAME=gitea-demo.yourdomain.com`

Note that it isn't obvious what the correct HOSTNAME should be as you will need something like `http://gitea-oc-builder.192.168.99.100.nip.io/` so the easy thing to do is create it with the command above then delete and recreate with:

```oc delete route/gitea
oc get routes
```

That will create the right default route that you can open in chrome. 