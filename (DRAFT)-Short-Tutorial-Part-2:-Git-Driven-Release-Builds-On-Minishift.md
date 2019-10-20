Minishift lets you run OKD on your laptop. This is the second part of a walk through that started with [Git Driven Deployments On Minishift](https://github.com/ocd-scm/ocd-meta/wiki/Short-Tutorial:-Git-Driven-Deployments-On-Minishift). In the first part, we used a generic OCD chart to deploy and update a pre-built images of a realword.io demo app. In this part, we will install some build infrastructure that responds to Git release webhook events to build and tag release images. This completes the picture of how to do end-to-end build and deployment of code driven by git.

Here is what this tutorial adds to the existing set up: 

![OCD Builder Sequence][ocd-build-sequence]

[ocd-build-sequence]: https://github.com/ocd-scm/ocd-meta/blob/master/imgs/ocd-release-build-sequence.png?raw=true "OCD Builder Sequence"

The reason that it has a lot of moving parts is a secure multi-tenant OpenShift cluster such as OpenShift Online Pro will not enable custom build types. Instead of one custom piece of logic doing everything we need to assemble some off-the-shelf pieces:

1. The `realworld-build-env` deployment will be a webhook deployment that simply extracts the tag number for a git release webhook. It then updates a standard `BuildConfig` to build the new git tag. 
1. The `realworld-build-env` build configuration will be a standard s2i build that pulls the code and builds an image pushed into the internal docker repo as `realworld-build-env:latest`. When first installed it builds the master branch. Whenever there is a git release it is updated to build the release tag. It builds the tagged code and push it into the internal docker repo as `realworld-build-env:latest`
1. The `tag-realworld-build-env` build configuration is a standard s2i build that is configured as a cascading build. It responds whenever there are pushes to `realworld-build-env:latest`. It doesn't actually do any building. The git repo it pulls from only as the image tagging script. The build is just a way to run the image tagging script that inspects the meta-data in the git repo for `realworld-build-env:latest` to learn the git tag. It then tags the `realworld-build-env:latest` image with the same git tag. 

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
      - deploy_env: 
        - name: OPENSHIFT_SERVER
          value: "{{ requiredEnv "OPENSHIFT_SERVER" }}"
```

## Prerequisites

You need to complete the first tutorial which will setup everything you need to deploy the build yaml above. It will also create a demo deployment that can deploy our release builds:

[Git Driven Deployments On Minishift](https://github.com/ocd-scm/ocd-meta/wiki/Short-Tutorial:-Git-Driven-Deployments-On-Minishift). 

At the end of that you should have a gitea repo `ocd-demo-env-short` that created the following releases: 

```
$ oc login https://192.168.99.100:8443/
$ export TILLER_NAMESPACE=tiller-namespace
$ helm list --namespace=ocd-short-demo
NAME                          	REVISION	UPDATED                 	STATUS  	CHART                        	APP VERSION	NAMESPACE     
ocd-short-demo-ocd-webhook    	2       	Mon Sep  2 07:14:59 2019	DEPLOYED	ocd-environment-webhook-1.0.1	           	ocd-short-demo
ocd-short-demo-realworld      	5       	Wed Sep  4 21:15:57 2019	DEPLOYED	ocd-deployer-1.0.0           	           	ocd-short-demo
```

## Build Infrastructure Set up

We are going to reuse the git repo and OCD webhook from the first short tutorial. If you haven’t yet completed that tutorial do so now.

Next we need create a new folder to hold the yaml file above. We can `mkdir build-realworld` for that and place the yaml above into it as a file `helmfile.yaml`. 

The next thing we need to do is define any new environment variables required by the build. We can look at the environment variables defined on the `ocd-environment-webhook` to see which environment variables are already supplied. In this case there are three new variables: 

 * `APP_KEY` which is a ReactJS security setting. 
 * `OCD_GIT_REPO` the git url of the code to pull and build onto a release image. We will need to setup a new git repo in Gitea running on Minishift and use its URL.
 * `OCD_GIT_PATH` the path named in the webhook event. We will be reusing the same git repo as we used in the first demo. 

We define these setting in an `envvars` file:

```sh
$ cat build-react/envvars
APP-KEY=changeme
```

Obviously, with a real build, you would use a strong random number generator to create the secret value. As the file contains a secret we should git-secret encrypt the file before committing it into Git. For the demo installed into Minishift wont bother to encrypt this file


# See Next

The [full tutorial](https://github.com/ocd-scm/ocd-meta/wiki/Full-Tutorial:-Minishift) shows how to set up everything up with multiple environments running on Minishift with promotion of images between environments. 