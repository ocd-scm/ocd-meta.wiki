Minishift lets you run OKD on your laptop. There is another short demo that shows [Git Driven Deployments On Minishift](https://github.com/ocd-scm/ocd-meta/wiki/Short-Tutorial:-Git-Driven-Deployments-On-Minishift) using pre-built images deployed onto Minishift. In this demo we will complete the picture by setting up a git webhook for tag events that triggers are release build that is  ready to deploy. The [full tutorial](https://github.com/ocd-scm/ocd-meta/wiki/Full-Tutorial:-Minishift) shows how to set up everything up with multiple environments on Minishift.

Here is what this shorter tutorial will setup: 

![alt text][ocd-build-sequence]

[ocd-build-sequence]: https://github.com/ocd-scm/ocd-meta/blob/master/imgs/build-sequence-diagram.png?raw=true "OCD Builder Sequence"

Fortunately the configuration to do this isn't so large: 

```yaml
repositories:
  - name: ocd-meta 
    url: https://ocd-scm.github.io/ocd-meta/charts
releases:
  - name:  {{ requiredEnv "ENV_PREFIX" }}-realworld
    labels:
      builder: realworld
    chart: ocd-meta/ocd-builder
    version: "1.0.0"
    values:
      - name: realworld
      - s2iimage: nodejs-8-rhel7
      - memory_limit: 1024Mi
      - source_repository_ref: master
      - insecureSkipTlsVerify: true
      - source_repository_url: {{ requiredEnv "OCD_GIT_REPO" }}
      - openshiftServer: "{{ requiredEnv "OPENSHIFT_SERVER" }}"
      - project: {{ requiredEnv "PROJECT" }}
      # note that this included file is git-secret encrypted!
      - "app_key.yaml"
  - name: {{ requiredEnv "ENV_PREFIX" }}-realworld-webhook
    labels:
      ocd-builder-webhook: realworld
    chart: ocd-meta/ocd-builder-webhook
    version: "1.0.0"
    values:
      - name: webhook-realworld
      - webhookRepFullname: {{ requiredEnv "OCD_GIT_PATH" }}
      - buildNamespace: {{ requiredEnv "PROJECT" }}
      - build: realworld
      - insecureSkipTlsVerify: true
      - deploy_env: 
        - name: OPENSHIFT_SERVER
          value: "{{ requiredEnv "OPENSHIFT_SERVER" }}"
```

In that `helmfile.yaml` there are two releases. One of them is of chart type 

## Prerequisites

You need to:

1. Install Minishift and get Helm and Tiller running. See these instructions [Helm Tiller on Minishift](https://github.com/ocd-scm/ocd-meta/wiki/Helm-Tiller-on-Minishift). 
1. Install Gitea on Minishift. See these instructions [Gitea On Minishift](https://github.com/ocd-scm/ocd-meta/wiki/Gitea-On-MiniShift)

That wiki page also explains how to set up a personal access token which is some uuid like "f64960a3a63f5b6ac17916c9be2dad8dc76c7131" which can be used to push changes without a username and password. 

## Code Setup

We need to load the demo code into a Gitea repo where we will setup a git release webhook. Create a Gitea repo `realworld-react-redux` then load the demo code into with:

```sh
git clone https://github.com/simbo1905/react-redux-realworld-example-app.git
cd react-redux-realworld-example-app
# this should print the gitea url. If it doesn't set it manually
GITEA_URL=$(oc get routes | awk '$1~/gitea/{print $2}')
echo $GITEA_URL
# set this to a access token created in Gitea to avoid having to use a username and password
ACCESS_TOKEN=f64960a3a63f5b6ac17916c9be2dad8dc76c7131
# set this to your username in gitea needed to get the url to your repo below 
USER_NAME=you_not_me
# add the gitea repo as a remote
git remote add minishift http://$ACCESS_TOKEN@$GITEA_URL/$USER_NAME/ocd-demo-env-short.git
# push the code into Gitea
git push minishift master
```
