This is the short tutorial that assumes you already have a CI/CD pipeline that creates a tagged image container. OCD has a component `ocd-builder` that you can fire on a git webhook to make a release build. That is covered in the full tutorial. This tutorial we will just focus on using a git webhook to drive `ocd-enviroment-webhook` to deploy pre-existing application containers. 

## Prerequisites

You need to install Minishift. I am unable to provide you support in getting MiniShift running. Use so.com and the minishift docs and community if you run into problems. Here are some hints about how I set it up and ran it on macOS:

```sh
brew cask install minishift
brew install kubernetes-helm
minishift start --vm-driver virtualbox --cpus 2 --memory 8GB --disk-size 100GB --profile helm211 --openshift-version v3.11.0
eval $(minishift oc-env)
```

## Setup

TODO