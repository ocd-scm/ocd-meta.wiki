Minishift lets you run OKD on your laptop. This demo builds upon the short demo that shows [Git Driven Deployments On Minishift](https://github.com/ocd-scm/ocd-meta/wiki/Short-Tutorial:-Git-Driven-Deployments-On-Minishift) using pre-built images deployed onto Minishift. In this demo we will reuse the same setup but complete the picture by setting up a git webhook for tag events that triggers are release build that is ready to deploy. That will move us away from taking tagged images published on a public repo and let us build secure images from a git release tag directly into openshift. 

Here is what this shorter tutorial will setup: 

![OCD Builder Sequence][ocd-build-sequence]

[ocd-build-sequence]: https://github.com/ocd-scm/ocd-meta/blob/master/imgs/ocd-release-build-sequence.png?raw=true "OCD Builder Sequence"

That seems like quite a lot of things. Fortunately it is a single release without a lot of configuration to run:

```yaml
repositories:
  - name: ocd-meta 
    url: https://ocd-scm.github.io/ocd-meta/charts
releases:
  - name:  {{ requiredEnv "ENV_PREFIX" }}-realworld
    labels:
      builder: realworld
    chart: ocd-meta/ocd-release-build
    version: "1.0.0"
    values:
      - name: {{ requiredEnv "ENV_PREFIX" }}-realworld
      - s2iimage: nodejs-8-rhel7
      - memory_limit: 1024Mi
      - source_repository_ref: master
      - insecureSkipTlsVerify: true
      - source_repository_url: "{{ requiredEnv "OCD_GIT_REPO" }}"
      - openshiftServer: "{{ requiredEnv "OPENSHIFT_SERVER" }}"
      - project: "{{ requiredEnv "PROJECT" }}"
      - build_env: 
        - name: APP_KEY
          value: "{{ requiredEnv "APP_KEY" }}"
      - webhookRepFullname: "{{ requiredEnv "OCD_GIT_PATH" }}"
      - buildNamespace: "{{ requiredEnv "PROJECT" }}"
      - build: realworld
      - insecureSkipTlsVerify: true
      - deploy_env: 
        - name: OPENSHIFT_SERVER
          value: "{{ requiredEnv "OPENSHIFT_SERVER" }}"
```

The reason that it has a lot of moving parts is that you are not able to run a custom build type of a secured multi-tenant OpenShift cluster such as Online Pro. Instead of one custom piece of logic doing everything we will assemble some off the shelf pieces:

1. The `realworld-build-env` deployment will be a webhook deployment that simply extracts the tag number and updates a standard build configuration to use the named tag. 
1. The `realworld-build-env` build configuration will be a standard s2i build that build pulls the code and build an image container that it pushes to the internal docker repo as `realworld-build-env:latest`. When we first install this build it will build the master branch and push it to latest which is the typical thing that a build vanilla build does. 
1. The `tag-realworld-build-env` build configuration is a standard s2i build that is configured as a cascading build that responds has a trigger whenever there are pushes to `realworld-build-env:latest`. It doesn't actually do an actual build. The git repo it pulls from only as the tagging script. It inspects the meta-data in the git repo for `realworld-build-env:latest` that includes the git tag that built the image then applies the tag to the image. 

## Prerequisites

You need to:

1. Install Minishift and get Helm and Tiller running. See these instructions [Helm Tiller on Minishift](https://github.com/ocd-scm/ocd-meta/wiki/Helm-Tiller-on-Minishift). 
1. Install Gitea on Minishift. See these instructions [Gitea On Minishift](https://github.com/ocd-scm/ocd-meta/wiki/Gitea-On-MiniShift)

That wiki page also explains how to set up a personal access token which is some uuid like "f64960a3a63f5b6ac17916c9be2dad8dc76c7131" which can be used to push changes without a username and password. 

## Code Setup

We need to load the demo code into a Gitea repo where we will set up a git release webhook. Create a Gitea repo `realworld-react-redux` then load the demo code into with:

```sh
git clone https://github.com/simbo1905/react-redux-realworld-example-app.git
cd react-redux-realworld-example-app
# this should print the gitea url. If it doesn't set it manually
GITEA_URL=$(oc get routes | awk '$1~/gitea/{print $2}')
echo $GITEA_URL
# set this to a access token created in Gitea to avoid having to use a username and password
ACCESS_TOKEN=3ce707af1259aae13ee82a85b6a3f6fbeb8982f8
# set this to your username in gitea needed to get the url to your repo below 
USER_NAME=simbo1905
# add the gitea repo as a remote
git remote add minishift http://$ACCESS_TOKEN@$GITEA_URL/$USER_NAME/realworld-react-redux.git
# push the code into Gitea
git push minishift master
```

## Build Infrastructure Setup

We do not recommend setting up a build environment by running local scripts. We recommend that you deploy and update a build environment by pushing a `helmfile.yaml` into a git repo. We could modify the [Short Tutorial: Git Driven Deployments On Minishift](https://github.com/ocd-scm/ocd-meta/wiki/Short-Tutorial:-Git-Driven-Deployments-On-Minishift) to deploy the yaml above. In the interest of time we will skip that and deploy the yaml directly: 

```sh
oc project gitea
# this should print the gitea url. If it doesn't set it manually
GITEA_URL=$(oc get routes | awk '$1~/gitea/{print $2}')
echo $GITEA_URL
# set this to a access token created in Gitea to avoid having to use a username and password
ACCESS_TOKEN=3ce707af1259aae13ee82a85b6a3f6fbeb8982f8
# set this to your username in gitea needed to get the url to your repo below 
USER_NAME=simbo1905
# add the gitea repo as a remote
oc logout
oc login -u admin -p admin
oc new-project build-env
oc project build-env
oc import-image nodejs-8-rhel7:latest --from='registry.access.redhat.com/rhscl/nodejs-8-rhel7:latest' --confirm
pushd /tmp
export TILLER_NAMESPACE=tiller-namespace
export ENV_PREFIX=build
export OCD_GIT_REPO=http://$ACCESS_TOKEN@$GITEA_URL/$USER_NAME/realworld-react-redux.git
export OPENSHIFT_SERVER=$(oc project |  awk '{
  str = $NF
  gsub(/"/, "", str)
  sub(/.$/, "", str)  
  print str
}')
export PROJECT=$(oc project --short)
export OCD_GIT_PATH=$USER_NAME/realworld-react-redux
export APP_KEY="base64:IigkzEpgQNbASQjHFXXNtxfF1+zHBbpMYAgBxosCisE="
wget https://gist.githubusercontent.com/simbo1905/662aedce794bd6b74301f61a8087f510/raw/cdff27fa710963e484f4b003975b84764b2f4433/helmfile.yaml
helmfile apply
SECRET_NAME=$(
    oc describe sa sa-tag-realworld |
    awk -F': *' '
        $2  { KEY=$1 ; VALUE=$2;  }
        !$2 {          VALUE=$1; }
        KEY=="Mountable secrets" && VALUE !~ /docker/ { gsub(/^[ \t]+/, "", VALUE);print VALUE }
    '
)
echo "SECRET_NAME=$SECRET_NAME"
oc patch -n "$PROJECT" bc/tag-realworld -p "$(
cat <<EOF
{
    "spec": {
        "source": {
            "secrets": [
                {
                    "secret": {
                        "name": "$SECRET_NAME"
                    },
                    "destinationDir": "/sa-secret-volume"
                }
            ]
        }
    }
}
EOF
)"
```

This should give us the two releases defined in the hemlfile:

```sh
$ helm list --namespace=build-env
NAME                    REVISION        UPDATED                         STATUS          CHART                           APP VERSION     NAMESPACE
build-realworld         1               Mon Sep  2 17:43:42 2019        DEPLOYED        ocd-builder-1.0.0                               build-env
build-realworld-webhook 1               Mon Sep  2 17:43:42 2019        DEPLOYED        ocd-builder-webhook-1.0.0                       build-env
```

### Release Build Webhook

Now that we have the build infrastructure we can look up the URL for the ocd-builder-webhook:

```sh
$ oc get route realworld-build-env | awk 'NR>1{print "http://" $2 "/hooks/ocd-builder"}'
http://webhook-realworld-build-env.192.168.99.100.nip.io/hooks/ocd-builder
```

We can also lookup the secret: 

```sh
$ oc describe dc realworld-build-env | grep WEBHOOK_SECRET | awk '{print $2}'
PMQPBPSbR7
```

We can now fill those into a release webhook within Gitea:

![Gitea Release Webhook][gitea-release-webhook]

[gitea-release-webhook]: https://github.com/ocd-scm/ocd-meta/blob/master/imgs/gitea-release-webhook.png?raw=true "Gitea Release Webhook"

When we create a release we will now see the webhook fire and a build get pushed. 

# See Next

The [full tutorial](https://github.com/ocd-scm/ocd-meta/wiki/Full-Tutorial:-Minishift) shows how to set up everything up with multiple environments running on Minishift with promotion of images between environments. 
