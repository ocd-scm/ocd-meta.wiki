This is the short tutorial that assumes you already have a CI/CD pipeline that creates a tagged image container. For example, you might be running Jenkins on OpenShift. We use ODC builder to build our release containers which is covered in the full tutorial. 

## Prerequisites

You need to install Minishift. I am unable to provide you support in getting MiniShift running. Use so.com and the minishift docs and community if you run into problems. Here are some hints about how I set it up and ran it on macOS:

```sh
brew cask install minishift
brew install kubernetes-helm
minishift start --vm-driver virtualbox --cpus 2 --memory 8GB --disk-size 100GB --profile helm211 --openshift-version v3.11.0
eval $(minishift oc-env)
```

## Build, Tag, Push the Demo App

Professional installations of openshift won't let you run containers as root. Using s2i images is by far the best way to not end up with a snowflake Dockerfile that you have to security patch. For example the latest rhel8 s2i images in the RedHat Container Catalogue are free to use but you do need to log in to their docker registry. Otherwise, you can find a community s2i image with alpine or whatever. Here for convenience we will use the centos7 s2i image:

```sh
git clone https://github.com/simbo1905/react-redux-realworld-example-app.git
cd react-redux-realworld-example-app
s2i --copy --incremental=true build . centos/nodejs-8-centos7 react-redux-realworld
```
