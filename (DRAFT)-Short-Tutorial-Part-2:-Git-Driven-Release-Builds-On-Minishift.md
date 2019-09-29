Minishift lets you run OKD on your laptop. This is the second part of a walk through that started with [Git Driven Deployments On Minishift](https://github.com/ocd-scm/ocd-meta/wiki/Short-Tutorial:-Git-Driven-Deployments-On-Minishift). In the first part, we installed then upgraded everything to run pre-built images. That will work out-of-the-box for teams that already have an existing build pipeline that creates and tags images. In this demo we will set up everything needed to create a tagged image from a git release webhook. We can then update the demo app to use the images that we built from a git release rather than images downloaded from the public release. 

Here is what this tutorial adds to the existing set up: 

![OCD Builder Sequence][ocd-build-sequence]

[ocd-build-sequence]: https://github.com/ocd-scm/ocd-meta/blob/master/imgs/ocd-release-build-sequence.png?raw=true "OCD Builder Sequence"

The reason that it has a lot of moving parts is that you are not able to run a custom build type of a secured multi-tenant OpenShift cluster such as OpenShift Online Pro. Instead of one custom piece of logic doing everything we need to assemble some off-the-shelf pieces:

1. The `realworld-build-env` deployment will be a webhook deployment that simply extracts the tag number for a git release webhook. It then updates a standard `BuildConfig` to build the new git tag. 
1. The `realworld-build-env` build configuration will be a standard s2i build that pulls the code and builds an image pushed into the internal docker repo as `realworld-build-env:latest`. When first installed it builds the master branch. Whenever there is a git release it is updated to build the release tag. The change in its configuration causes it to build the tagged code and push it into the internal docker repo as `realworld-build-env:latest`
1. The `tag-realworld-build-env` build configuration is a standard s2i build that is configured as a cascading build. It responds whenever there are pushes to `realworld-build-env:latest`. It doesn't actually do any building. The git repo it pulls from only as the image tagging script. The build is just a way to run the image tagging script that inspects the meta-data in the git repo for `realworld-build-env:latest` to learn the git tag built into the image. It then tags the `realworld-build-env:latest` image with the git tag. 

Fortunately, it is a single release without a lot of configuration:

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

## Prerequisites

[Git Driven Deployments On Minishift](https://github.com/ocd-scm/ocd-meta/wiki/Short-Tutorial:-Git-Driven-Deployments-On-Minishift). 

At the end of that you should have a gitea repo `ocd-demo-env-short` that recated the following releases: 

```
$ oc login https://192.168.99.100:8443/
$ export TILLER_NAMESPACE=tiller-namespace
$ helm list --namespace=ocd-short-demo
NAME                          	REVISION	UPDATED                 	STATUS  	CHART                        	APP VERSION	NAMESPACE     
ocd-short-demo-ocd-webhook    	2       	Mon Sep  2 07:14:59 2019	DEPLOYED	ocd-environment-webhook-1.0.1	           	ocd-short-demo
ocd-short-demo-realworld      	5       	Wed Sep  4 21:15:57 2019	DEPLOYED	ocd-deployer-1.0.0           	           	ocd-short-demo
```

## Build Infrastructure Setup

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