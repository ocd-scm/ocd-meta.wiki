## Overview 

These instructions cover setting up on http://openshift.com. You will need some separate openshift accounts to run the OCD webhooks, and optionally the Slackbot. To do this you need to sign-up for one or more free accounts using email addresses and add them as [collaborators](https://blog.openshift.com/add-collaborators-openshift-online-pro-account/) to your premium account. 

## 0. Setup Logins, Projects, And Git Reps

All projects on the shared openshift clusters must have unique names. These instructions assume that "your-" is the prefix you add to your projects. You should use your own meaningful prefix such as your company name. We will also assume that you start out with three projects: 

* `your-eng` - The engineering environment. This will hold tiller, the openshift builds and optionally the slackbot.
* `your-staging` - The staging environment. This is where pre-live testing of code and configuration occurs. 
* `your-live` - The live environment. This is the production environment. 

You also need a git repo to host the Helmfile configuration that you install into each environment. We recommend a repo per environment, e.g:

* `env-your-eng`
* `env-your-staging`
* `env-your-live`

You now need to grant the login that you will use for the OCD webhook the "Edit" role on your project. Ideally, you would use a login per environment (one each for eng, staging and live) and a separate login for the slackbot. "View Membership" and then "Edit Membership" of those projects and give the login(s) that you will run the 

## 1. Install Tiller

First, make sure that you download a compatible version of helm (we currently run v2.11.0), and install tiller into the engineering project using [this script](https://raw.githubusercontent.com/ocd-scm/ocd-meta/v0.1.0/install-tiller.sh). Here is a shortcut to do that don't forget to change the project name to your company prefix: 

```
oc project your-eng && curl -L https://bit.ly/2GRMjlm  -o /tmp/install-tiller.sh && chmod +x /tmp/install-tiller.sh && /tmp/install-tiller.sh
```

Ensure that the created `tiller` user has `edit` ability to create objects in all of the environments:

```
oc adm policy add-role-to-user edit -z tiller
```

Ensure that you set the TILLER_NAMESPACE to be the same location and initialize helm (don't forget to change `your-` to be your company prefix):

```
export TILLER_NAMESPACE=your-eng
helm init --client-only
helm version
```

You may want to set the `TILLER_NAMESPACE` via your bash profile. 

## 2. Initialize The Engineering Environment

The `ocd-environment-webhook` chart installs a git webhook receiver that syncs a set of Helmfiles within git into an openshift project. We install the environment webhook into the engineering environment by running the wizard script: 

```
cd /tmp
curl -L https://github.com/ocd-scm/ocd-environment-webhook/archive/0.2.0.tar.gz | tar zxf - \
&& cd ocd-environment-webhook-0.2.0 \
&& ./wizard.sh
```

The wizard will guess some defaults but let you override them. You need three key pieces of information: 

1. The openshift.com username to issue helm commands with. See step 0 above to "Edit Membership" of your project to add this account. 
2. The password for the username.
3. The GIT URL of your Git repo `env-your-eng` 

If you have a private repo you may want to use an SSH URL for git else generate a personal access token e.g.:

`https://8e35357xxxx6a9097xxxxxf5cd65xxxxxxe@github.com/your-project/env-your-eng.git`

Once the wizard has run check what it has installed:

```
NAME                         	REVISION	UPDATED                 	STATUS  	CHART                        	APP VERSION	NAMESPACE  
your-eng-ocd-credentials  	1       	Wed Jan  2 21:39:32 2019	DEPLOYED	ocd-secret-1.0.0             	           	your-eng
your-eng-ocd-webhook      	2       	Thu Jan  3 07:34:18 2019	DEPLOYED	ocd-environment-webhook-1.0.0	           	your-eng
```

Two releases have been installed. The chart type of the first release is an `ocd-secret` chart. This is simply a kubernetes secret holding the openshift login details you provided to the wizard. The second instance is of type `ocd-environment-webhook` instance. We will point a GitHub webhook from the `env-your-eng` at this application. When a GitHub webhook event fires into this application it will use the secret details to connect to Helm Tiller and have it install the Helmfile within the git repo. 

## 3. Setup Up The Demo Build Infrastructure

First fork the demo application repo [simbo1905/react-redux-realworld-example-app](https://github.com/simbo1905/react-redux-realworld-example-app). You want to create your own fork as in the demo a webhook event of a release in the repo will build a container image with the same tag. Later on, we will demo promoting the image with the release tag through the environments. 

Next we want to import the demo build environment configuration from [ocd-scm/ocd-demo-env-build](https://github.com/ocd-scm/ocd-demo-env-build) into you engineering repo `env-your-eng`. The cleanest way to do that is to grab the latest zip file: 

```
cd env-your-eng
wget https://github.com/ocd-scm/ocd-demo-env-build/archive/v1.0.0-M1.tar.gz && tar zxf v1.0.0-M1.tar.gz
```

Now edit `./realworld-react-redux/helmfile.yaml` and replace my get URL and name to match yours at [line 28](https://github.com/ocd-scm/ocd-demo-env-build/blob/015b76f8b1b71423a96a354db6e0095396bdbdef/realworld-react-redux/helmfile.yaml#L28) and [line 36](https://github.com/ocd-scm/ocd-demo-env-build/blob/015b76f8b1b71423a96a354db6e0095396bdbdef/realworld-react-redux/helmfile.yaml#L36). 

If you want to use a [GPG private key for secrets](https://github.com/ocd-scm/ocd-meta/wiki/Encrypting-Secrets#using-a-gnupg-private-key) you should [load the passphrase for the GPG private key](https://github.com/ocd-scm/ocd-meta/wiki/Encrypting-Secrets#load-the-gpg-private-key-passphrase). As there isn't anything actually secret in the demo application I will 

Before you push up the changes to your environment we want to set a webhook on your `env-your-eng` that will hit your `ocd-environment-webhook` that you installed in step 2 above. 