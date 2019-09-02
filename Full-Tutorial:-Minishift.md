### OCD Demo on Minishift

These instructions show how to set up an engineering (build) environment, a staging (test) environment, and a live environment on minishift that runs a reactjs app from [realworld.io](https://github.com/gothinkster/realworld). There is another set of instructions that show how to run the same demo on openshift online pro using github to host all the sample configuration. 

Here is a sequence diagram of the components that we will install into each project that represents a logical environment:

![ocd environment sequence diagram](https://ocd-scm.github.io/ocd-meta/imgs/ocd-env-webhook-sequence-gitea.png)

Referring to the above diagram:

* We will install Gitea an opensource git server that works like github within minishift. It will fire webhook events to drive installing the configuration from git push event and start app builds from git release (tag) events. 
* We will install one instance of `ocd-environment-webhook` per logical environment. This is a small [adnanh/webhook](https://github.com/adnanh/webhook) go app that checks out our config rep and runs [helmfile](https://github.com/roboll/helmfile) to install and upgrade our applications.   
* We will run on an instance of Tiller the Helm server. This will install all the OCD releases defined in the helmfile.yaml file in our environment git repo. These are git webhook handlers, builds that create container images based on git release (tag) events, deployments to run our tagged containers, as well as secrets and config maps that configure our apps. 

## Installing Minishift

The most common problem with running Minishift is clashes with older installations of virtual machine software or virtualisation drivers. As Minishift can run on three different operating systems using more than one virtualization technology on each so I am unable to provide any support. Please seek support for running Minishift on so.com and the minishift community documentation. Here are the steps for how I set it up on macOS. You may find you need to upgrade or downgrade VirtualBox to find a version compatible with the minishift version you use. Here I am using openshift v3.11.0 if you run into version mismatches you might try upgrading to newer version of openshift: 

```
brew cask install minishift
brew install kubernetes-helm
minishift start --vm-driver virtualbox --cpus 2 --memory 8GB --disk-size 100GB --profile helm211 --openshift-version v3.11.0
eval $(minishift oc-env)
```

If you find bugs running OCD against a newer version of openshift running in a _working_ Minishift please do raise a GitHub issue.

## Helm Tiller on Minishift

Note that Safari doesn't like the minishift ssl cert you will have to use Chrome to run the web console. 
You can install Minishift and Tiller (the Helm server) on minishift on MacOS with a VirtualBox VM using: 

```
# we need the oc commandline tool
brew install openshift-cli
# helm will install tiller and be our local tool to work with charts and releases
brew install kubernetes-helm
# surprise! there is no true superuser by default you have to apply it as an add-on. 
minishift addon apply admin-user
# note as the superuse to install tiller into its own namespace
oc login -u admin -p admin
# important! OCD demo scripts expect to `export TILLER_NAMESPACE=tiller-namespace` matches this project:
oc new-project tiller-namespace
# create a system account for tiller
oc create sa tiller
# in a real cluster I wouldn't grant Tiller cluster admin I would grant it edit on specific projects
oc adm policy add-cluster-role-to-user cluster-admin -z tiller
# the default developer user must be able to "see" teller from outside of minishift
oc policy add-role-to-user view developer -n tiller-namespace
oc create role podreader --verb=get,list,watch --resource=pod -n tiller-namespace
oc adm policy add-role-to-user podreader developer --role-namespace=tiller-namespace -n tiller-namespace
# our regular developer user must be able to communicate with tiller from outside of minishift
oc create role portforward --verb=create,get,list,watch --resource=pods/portforward -n tiller-namespace
oc adm policy add-role-to-user portforward developer --role-namespace=tiller-namespace -n tiller-namespace
# our regular develpoer should see that the roles are installed when running the wizard to not get warnings
oc create role rolereader --verb=get,list,watch --resource=roles -n tiller-namespace
oc adm policy add-role-to-user rolereader developer --role-namespace=tiller-namespace -n tiller-namespace

# install tiller
helm init --service-account tiller --tiller-namespace tiller-namespace
# Note: you will need to export this env var in every shell you wish to use 'helm list' etc
export TILLER_NAMESPACE=tiller-namespace
```

Note that we installed tiller using the super admin login that isn't setup by default. Obviously, on a real openshift cluster you would only grant edit or admin writes to developers to specific openshift projects. The openshift online pro version of these instructions show how to set up and run OCD on a multitenant cluster as a normal user. You don't need cluster admin to use OCD you can run it on an service where you only have project owner and project admin access to your own namespace. 

## Gitea on Minishift

We need to fire and catch git webhooks events. Github.com cannot hit your machine without opening up ports to the internet. Instead, you can follow the instructions on this wiki to host a Gitea server within minishift. You will also want to create a personal access token so that you don't need to supply a username/password e.g.: `http://access-token@gitea-gitea.192.168.99.101.nip.io/username/env-eng.git`

After you have installed Gitea using the instruction on this wiki clone the demo app at [simbo1905/react-redux-realworld-example-app](https://github.com/simbo1905/react-redux-realworld-example-app) to your laptop. Create an empty Gitea repo on minishift called `realworld-react-redux` (use this shorter name!) and push the code into Gitea: 

```
# note! look in the minishift webconsole to see the hostname used by gitea
git remote add minishift http://<personal-access-token>@<gitea-url.<your-ip>.nip.io/<you>/react-redux-realworld
git push minishift master
```

Clone the demo config repo at [ocd-scm/ocd-demo-env-build](https://github.com/ocd-scm/ocd-demo-env-build). Create an empty Gitea repo on minishift called `env-eng` and push the demo config into it: 

```
git remote add minishift http://<personal-access-token>@<gitea-url.<your-ip>.nip.io/your/env-eng
git push minishift master
```

Edit the config file `./realworld-react-redux/envvars` in your `env-eng` to point to your gitea copy of the `realworld` repo. This is so that you build can your own version of the demo code from your own git release tags using your own gitea release webhooks events. Now commit this change to the config repo and push it up to gitea. 

## Initialize The Engineering Environment

Okay, now we have the prerequisite components we can set up an engineering (build) environment. Set an env var to be your project name:

```
export PROJECT=your-eng
```

Create the oc project and load the passphrase for the GPG private key that is in the demo configuration: 

```
oc new-project $PROJECT
oc create -f - <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: openshift-passphrase
stringData:
  passphrase: 026Kwzeu+8OyC6VyfWJM
EOF
```

Run the ocd-environment-webhook `wizard.sh` to install the `ocd-environment` webhook into minishift giving it the gitea repo URL of the demo config (including your personal access token). You will be asked for the name of the build image namespace which is the current project. Use the defaults for the rest:

```
pushd /tmp && oc project $PROJECT && curl -L https://github.com/ocd-scm/ocd-environment-webhook/archive/v1.0.1.tar.gz | tar zxf - \
&& cd ocd-environment-webhook-1.0.1 \
&& ./wizard.sh && popd
``` 

Here is a transcript of running on my local minishift:

```
○ → ./wizard.sh 
OCD_PROJECT=your-eng
OCD_SERVER=192.168.99.100:8443
The git repo url? http://8a0b82563b5c93f3b1137dd21be60b6c8c85569e@gitea-gitea.192.168.99.100.nip.io/simbo1905/env-eng.git
The project where the images are built and promoted from? your-eng
Repo name? (default: simbo1905/env-eng): 
Branch ref? (default: refs/heads/master): 
Chart instance prefix? (default: your-eng): 
Use --insecure-no-tls-verify? (default: false): 
Chatbot base64 encoded notify script? 
Value of --oc-server: 192.168.99.100:8443
```

Check that it has successfully deployed the release which would look something like: 

```
$ helm list | awk -v PROJECT=$PROJECT '$NF==PROJECT{print $0}'
your-eng-ocd-webhook    2               Sun Jan 20 01:50:22 2019        DEPLOYED        ocd-environment-webhook-1.0.1                   your-eng
```

Next setup a webhook on Gitea for the `env-eng` to hit the oc-environment-webhook supplying the secret. We can generate the host/port of the webhook with an oc lookup:

```
oc get route ocd-environment | awk 'NR>1{print "http://" $2 "/hooks/ocd-environment-webhook"}'
```

We can set up the gitea webhook of type `application-json` to push all events to the URL of the ocd-environment webhook with the secret shown by: 

```
oc describe dc ocd-environment-webhook | grep WEBHOOK_SECRET | awk '{print $2}'
```

Here is what the webhook looks like on my gitea: 

![](https://ocd-scm.github.io/ocd-meta/imgs/gitea-webhook.png)

You fire the webhook by either using the gitea web ui to edit the readme.md or by pushing to the gitea repo. You should see in the logs of the webhook deployment that it run helmfile to install the webhook that will build our app from a git release event. This will appear on the overview: 

![](https://ocd-scm.github.io/ocd-meta/imgs/minishift-builder-webhook.png)

We can also list in helm the releases that it has installed:

```
$ helm list | awk -v PROJECT=$PROJECT '$NF==PROJECT{print $0}'
your-eng-ocd-webhook                    1               Sun Jan 20 03:05:00 2019        DEPLOYED        ocd-environment-webhook-1.0.0                   your-eng
your-eng-realworld-react-redux          1               Sun Jan 20 03:05:31 2019        DEPLOYED        ocd-builder-1.0.0                               your-eng
your-eng-realworld-react-redux-webhook  1               Sun Jan 20 03:05:31 2019        DEPLOYED        ocd-builder-webhook-1.0.0                       your-eng
```

Now we can create a webhook on the gitea demo code repo of type 'application/json' for events 'releases' with the URL shown by: 

```
oc get route webhook-realworld | awk 'NR>1{print "http://" $2 "/hooks/ocd-builder"}'
```

and with the secret shown by: 

```
oc describe dc webhook-realworld | grep WEBHOOK_SECRET | awk '{print $2}'
```

Now on the gitea web ui go to 'release' create a new release of the demo code starting with 'v' such as 'v0.0.1'. 

## Staging Environment

Clone the staging config repo at [ocd-scm/ocd-demo-env-staging](https://github.com/ocd-scm/ocd-demo-env-staging). Create an empty Gitea repo on minishift called `env-staging` and push the demo config into it: 

```
git remote add minishift http://<personal-access-token>@<gitea-url.<your-ip>.nip.io/your/env-staging
git push minishift master
```

Set up the openshift project and load the GPG passphrase to decrypt config secrets:

```
export PROJECT=your-staging
oc new-project $PROJECT
oc create -f - <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: openshift-passphrase
stringData:
  passphrase: 026Kwzeu+8OyC6VyfWJM
EOF
```

Obviously, you would create your own passphrase protected GPG key but that one is what is used in the demo git repo you uploaded into Gitea.

Run the ocd-environment-webhook `wizard.sh` to install the `ocd-environment` webhook into minishift giving it the gitea repo URL of the staging config (including your personal access token). Set the build namespace to be `your-eng` and use the defaults for the rest. 

Now print out the webhook URL and secret to configure a gitea webhook to fire config changes into our project:

```
# print the URL
oc get route ocd-environment | awk 'NR>1{print "http://" $2 "/hooks/ocd-environment-webhook"}'
# print the webhook secret
oc describe dc ocd-environment-webhook | grep WEBHOOK_SECRET | awk '{print $2}'
```

In Gitea setup a new webhook on the `your-staging` of type json repo using the URL and secret printed by those commands. Hit the 'Test Webhook' button and watch the logs of the webhook to see it run. Check what it installs:

```
$ helm list --namespace=your-staging
NAME                            REVISION        UPDATED                         STATUS          CHART                           APP VERSION     NAMESPACE
your-eng-ocd-webhook            1               Sun Jan 27 07:35:48 2019        DEPLOYED        ocd-environment-webhook-1.0.0                   your-eng
your-eng-realworld              1               Sun Jan 27 07:36:19 2019        DEPLOYED        ocd-builder-1.0.0                               your-eng
your-eng-realworld-webhook      1               Sun Jan 27 07:36:19 2019        DEPLOYED        ocd-builder-webhook-1.0.0                       your-eng

```

We should also see the new app deploy and the url to open up the running app is shown by:

```
$ oc get route realworld-react-redux | awk '{print $2}'
HOST/PORT
realworld-react-redux-your-staging.192.168.99.100.nip.io
```

## Live Setup

This is identical to the staging setup. We recommend a repo per environment as git repo permission are on a repo level and you might want to restrict who is writing to the production git repo when it is automatically deployed. We should also note that config and secrets don't flow between environments so branches are not an entirely natural solution. 

```
oc new-project your-live
```

Clone the staging config repo at [ocd-scm/ocd-demo-env-live](https://github.com/ocd-scm/ocd-demo-env-live). Create an empty Gitea repo on minishift called `env-live` and push the demo config into it: 

```
git remote add minishift http://<personal-access-token>@<gitea-url.<your-ip>.nip.io/your/env-staging
git push minishift master
```

Set up the openshift project and load the GPG passphrase to decrypt config secrets:

```
export PROJECT=your-live
oc new-project $PROJECT
oc create -f - <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: openshift-passphrase
stringData:
  passphrase: 026Kwzeu+8OyC6VyfWJM
EOF
```

Obviously, you would create your own passphrase protected GPG key but that one is what is used in the demo git repo you uploaded into Gitea.

Run the ocd-environment-webhook `wizard.sh` to install the `ocd-environment` webhook into minishift giving it the gitea repo URL of the live config (including your personal access token). You will also need to set the build namespace to be `your-eng` and use the defaults for the rest. 

Now print out the webhook URL and secret to configure a gitea webhook to fire config changes into our project:

```
# print the URL
oc get route ocd-environment | awk 'NR>1{print "http://" $2 "/hooks/ocd-environment-webhook"}'
# print the webhook secret
oc describe dc ocd-environment-webhook | grep WEBHOOK_SECRET | awk '{print $2}'
```

In Gitea setup a new webhook on the `your-live` of type json repo using the URL and secret printed by those commands. Hit the 'Test Webhook' button and watch the logs of the webhook to see it run. Check what it installs:

```
$ helm list --namespace=your-live
NAME                            REVISION        UPDATED                         STATUS          CHART                           APP VERSION     NAMESPACE
your-eng-ocd-webhook            1               Sun Jan 27 07:35:48 2019        DEPLOYED        ocd-environment-webhook-1.0.0                   your-eng
your-eng-realworld              1               Sun Jan 27 07:36:19 2019        DEPLOYED        ocd-builder-1.0.0                               your-eng
your-eng-realworld-webhook      1               Sun Jan 27 07:36:19 2019        DEPLOYED        ocd-builder-webhook-1.0.0                       your-eng

```

We should also see the new app deploy and the url to open up the running app is shown by:

```
$ oc get route realworld-react-redux | awk '{print $2}'
HOST/PORT
realworld-react-redux-your-staging.192.168.99.100.nip.io
```

### Troubleshooting

wizard.sh errors saying `Error from server (Forbidden): .. User "developer"` can happen after restarting minishift as the permission don't seem to flush to etcd properly on restart. You need to go back to the minishift setup instruction and rerun the commands to permission the developer user. 

Webhook log `forbidden permission denied` errors saying `no RBAC` and `use x can y z`.  If you look at `oc policy who-can y z` it says user x can do that. Doing `minishift stop` then starting it up again seems to put things back into a consistent state. 

### What Next?

See the [Example Environment Layout](https://github.com/ocd-scm/ocd-meta/wiki/Example-Environment-Layout) for an overview of how to run a more sophisticated set of apps with shared secrets and automate restarts of apps when secrets have been updated.