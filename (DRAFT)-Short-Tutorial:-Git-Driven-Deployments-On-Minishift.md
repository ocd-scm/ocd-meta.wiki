This is the short tutorial deploys and upgrades a tagged image container from hub.docker.com. The larger OCD tutorial shows how to create your own private release builds inside of OKD using a git webhook and `ocd-builder`. This shorter tutorial we will only show using a git webhook to drive `ocd-environment-webhook` to deploy prebuilt images. Here is what we will set up: 

![ocd environment sequence diagram](https://ocd-scm.github.io/ocd-meta/imgs/ocd-env-webhook-sequence-gitea.png)

Referring to the above diagram:

* We will install Gitea an opensource git server that works like github within minishift. It will fire webhook events to drive installing configuration from git push event and start app builds from git release (tag) events. 
* We will install one instance of `ocd-environment-webhook` per logical environment. This is a small [adnanh/webhook](https://github.com/adnanh/webhook) go app that checks out our config rep and runs [helmfile](https://github.com/roboll/helmfile) to install and upgrade our applications.   
* We will run on an instance of Tiller the Helm server. This will install all the OCD releases defined in the helmfile.yaml file in our environment git repo. These are git webhook handlers, builds that create container images based on git release (tag) events, deployments to run our tagged containers, as well as secrets and config maps that configure our apps. 




## Prerequisites

You need to install Minishift. Please use stackoverflow and the minishift docs and community if you run into problems. Here are some hints about how I get it up and running on macOS:

```sh
brew cask install minishift
brew install kubernetes-helm
minishift start --vm-driver virtualbox --cpus 2 --memory 8GB --disk-size 100GB --profile helm211 --openshift-version v3.11.0
eval $(minishift oc-env)
```

## Helm Tiller on Minishift

Note that Safari doesn't like the minishift ssl cert you will have to use Chrome to run the web console. 
You can install Minishift and Tiller (the Helm server) on minishift on MacOS with a VirtualBox VM using: 

```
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

We need to fire and catch git webhooks events. Github.com cannot hit your machine without opening up ports to the internet. Instead, you can follow the instructions on this wiki to [host a Gitea server within minishift](https://github.com/ocd-scm/ocd-meta/wiki/Gitea). 

You will also want to create a personal access token which is some uuid like "f64960a3a63f5b6ac17916c9be2dad8dc76c7131" so that you can supply it as credentials in the git url so that you don't need to type the username and passsword e.g.: `http://f64960a3a63f5b6ac17916c9be2dad8dc76c7131@gitea-gitea.192.168.99.101.nip.io/username/env-eng.git`

After you have installed Gitea clone the demo app at https://github.com/ocd-scm/ocd-demo-env-short.git to your laptop. Create an empty Gitea repo on minishift called `ocd-demo-env-short` and push the code into Gitea: 

```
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

Clone the demo config repo at [ocd-scm/ocd-demo-env-build](https://github.com/ocd-scm/ocd-demo-env-build). Create an empty Gitea repo on minishift called `env-eng` and push the demo config into it: 

```
git remote add minishift http://<personal-access-token>@<gitea-url.<your-ip>.nip.io/your/env-eng
git push minishift master
```

Edit the config file `./realworld-react-redux/envvars` in your `env-eng` to point to your gitea copy of the `realworld` repo. This is so that you build can your own version of the demo code from your own git release tags using your own gitea release webhooks events. Now commit this change to the config repo and push it up to gitea. 


TODO