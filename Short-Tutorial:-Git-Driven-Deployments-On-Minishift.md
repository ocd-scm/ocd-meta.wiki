This is the short tutorial deploys and upgrades a tagged image container from hub.docker.com. The larger OCD tutorial shows how to create your own private release builds inside of OKD using a git webhook and `ocd-builder`. This shorter tutorial we will only show using a git webhook to drive `ocd-environment-webhook` to deploy a prebuilt image from the docker.io public registry. Here is what we will set up: 

![ocd environment sequence diagram](https://ocd-scm.github.io/ocd-meta/imgs/ocd-env-webhook-sequence-gitea.png)

Referring to the above diagram:

* We will install Gitea an opensource git server that works like github within minishift. It will fire webhook events to drive installing configuration from git push event and start app builds from git release (tag) events. 
* We will install one instance of `ocd-environment-webhook` per logical environment. This is a small [adnanh/webhook](https://github.com/adnanh/webhook) go app that checks out our config rep and runs [helmfile](https://github.com/roboll/helmfile) to install and upgrade our applications.   
* We will run on an instance of Tiller the Helm server. This will install all the OCD releases defined in the helmfile.yaml file in our environment git repo. These are git webhook handlers, builds that create container images based on git release (tag) events, deployments to run our tagged containers, as well as secrets and config maps that configure our apps. 

## Prerequisites

You need to install Minishift and get Helm and Tiller running. Please see these instructions [Helm Tiller on Minishift](https://github.com/ocd-scm/ocd-meta/wiki/Helm-Tiller-on-Minishift). 
## Gitea on Minishift

We need to fire and catch git webhooks events. Github.com cannot hit your machine without opening up ports to the internet. Instead, you can follow the instructions on this wiki to [host a Gitea server within minishift](https://github.com/ocd-scm/ocd-meta/wiki/Gitea). You will also want to create a personal access token which is some uuid like "f64960a3a63f5b6ac17916c9be2dad8dc76c7131" so that you can supply it as credentials in the git url. That is covered on that page. 

After you have installed Gitea clone the demo app at https://github.com/ocd-scm/ocd-demo-env-short.git to your laptop. Create an empty Gitea repo on minishift called `ocd-demo-env-short` and push the code into Gitea: 

```sh
# this should print the gitea url. If it doesn't set it manually
GITEA_URL=$(oc get routes | awk '$1~/gitea/{print $2}')
# set this to your access token
ACCESS_TOKEN=f64960a3a63f5b6ac17916c9be2dad8dc76c7131
# set this to your username in gitea that matches where you repos are 
USER_NAME=simbo1905
# add the code into gitea
git remote add minishift http://$ACCESS_TOKEN@$GITEA_URL/$USER_NAME/ocd-demo-env-short.git
git push minishift master
```

# Install ocd-environment-webhook

Create a new project and load the webhook into it: 

```sh
oc logout ; oc login -u developer -p password
echo use this git repo url http://$ACCESS_TOKEN@$GITEA_URL/$USER_NAME/ocd-demo-env-short.git
# this must match where tiller is installed
export TILLER_NAMESPACE=tiller-namespace
# create a new proje t
export PROJECT=ocd-short-demo
oc new-project $PROJECT
oc project $PROJECT
# upgrade to admin
oc logout ; oc login -u admin -p admin
oc project $PROJECT
pushd /tmp && oc project $PROJECT && curl -L https://github.com/ocd-scm/ocd-environment-webhook/archive/v1.0.1.tar.gz | tar zxf - \
&& cd ocd-environment-webhook-1.0.1 \
&& ./wizard.sh && popd
```

It will then ask you questions such as what his the git url of the code it will checkout. Here is a transcript of setting up on my laptop:

```sh
OCD_PROJECT=ocd-short-demo
OCD_SERVER=192.168.99.100:8443
The git repo url? http://6d42f3eb637f802cf0b2d17411ae2c2d26eefa54@gitea-gitea.192.168.99.100.nip.io/simbo1905/ocd-demo-env-short.git
The project where the images are built and promoted from? ocd-short-demo
Repo name? (default: simbo1905/ocd-demo-env-short): 
Branch ref? (default: refs/heads/master): 
Chart instance prefix? (default: ocd-short-demo): 
Use --insecure-no-tls-verify? (default: false): 
Chatbot base64 encoded notify script? 
Value of --oc-server: 192.168.99.100:8443
Value of --tiller-namespace: tiller-namespace
Value of --namespace: ocd-short-demo
Value of --insecure-no-tls-verify: false
Value of --git-url: http://6d42f3eb637f802cf0b2d17411ae2c2d26eefa54@gitea-gitea.192.168.99.100.nip.io/simbo1905/ocd-demo-env-short.git
Value of --git-name: simbo1905/ocd-demo-env-short
Value of 'webhook-ref': 
```

Check that it has successfully deployed the release which would look something like: 

```
$ helm list | awk -v PROJECT=$PROJECT '$NF==PROJECT{print $0}'
ocd-short-demo-ocd-webhook	2       	Mon Sep  2 07:14:59 2019	DEPLOYED	ocd-environment-webhook-1.0.1	           	ocd-short-demo
```

Next setup a webhook on Gitea for the `ocd-demo-env-short` repo to hit the oc-environment-webhook supplying the secret. We can use oc to generate the webhook URL :

```sh
$ oc get route ocd-environment | awk 'NR>1{print "http://" $2 "/hooks/ocd-environment-webhook"}'
```

That outputs for me "http://ocd-environment-ocd-short-demo.192.168.99.100.nip.io/hooks/ocd-environment-webhook". We also need to know the webhook secret to authenticate the git server to the webhook app. You can look that up with: 

```sh
oc describe dc ocd-environment-webhook | awk '$1~/WEBHOOK_SECRET:/{print $2}'
```

That outputs a random 10 char alphanumeric password. Use the gitea console to go to the settings for the repo and set up a webhook of type `application-json` to push all events to the webhook. Here is what such a webhook looks like on my gitea you will have to set your own details: 

![](https://ocd-scm.github.io/ocd-meta/imgs/gitea-webhook.png)