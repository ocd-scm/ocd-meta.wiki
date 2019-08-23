This is the short tutorial that assumes you already have a CI/CD pipeline that creates a tagged image container. For example, you might be running Jenkins on OpenShift. We use ODC builder to build our release containers which is covered in the full tutorial. 

# Prerequisites

You need to install Minishift. I am unable to provide you support in getting MiniShift running. Use so.com and the minishift docs and community if you run into problems. Here are some hints about how I set it up and ran it on macOS:

```sh
brew cask install minishift
brew install kubernetes-helm
minishift start --vm-driver virtualbox --cpus 2 --memory 8GB --disk-size 100GB --profile helm211 --openshift-version v3.11.0
eval $(minishift oc-env)
```
