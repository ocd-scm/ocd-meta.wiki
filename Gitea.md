# Gitea On MiniShift

To test git webhooks you can use Gitea installed using the approach at https://github.com/wkulhanek/docker-openshift-gitea i.e., 

```
# [OPTIONAL] install into its own project
oc new-project gitea
# compute the minishift nip.io url that will point to your local minishift
PROJECT=$(oc project --short)
MINISHIFT_IP=$(oc project | sed 's/.*\/\([0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}\).*/\1/g')
GITEA_URL="gitea-${PROJECT}.${MINISHIFT_IP}.nip.io"
# run the template setting the route to the current local url
oc new-app -f https://raw.githubusercontent.com/wkulhanek/docker-openshift-gitea/master/openshift/gitea-persistent-template.yaml --param=HOSTNAME=${GITEA_URL}
```

That guesses the correct HOSTNAME as something like `gitea-ocd-builder.192.168.99.100.nip.io/`. If it guesses wrong simply run:

```
oc delete route/gitea
oc expose svc gitea
oc get routes
```

That will recreate the right default route URL that you can open in chrome. 

If your locally testing Gitea on Minishift you probably want to use a "personal access token" which is a random GUI rather than an ssh key for your git url for push access, e.g.

```
$ git remote show minishift
* remote minishift
  Fetch URL: http://ffdbaa5f8689920e9389ad321760a65f0ead6d91@gitea-gitea.192.168.99.100.nip.io/simbo1905/env-build.git
  Push  URL: http://ffdbaa5f8689920e9389ad321760a65f0ead6d91@gitea-gitea.192.168.99.100.nip.io/simbo1905/env-build.git
  HEAD branch: master
  Remote branch:
    master tracked
  Local branch configured for 'git pull':
    master merges with remote master
  Local ref configured for 'git push':
    master pushes to master (up to date)
```

Then you can `git push minishift master` local changes into Minishift to test your configuration. 