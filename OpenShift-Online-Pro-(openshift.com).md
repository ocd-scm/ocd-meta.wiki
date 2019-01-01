# Overview

These instructions cover setting up on http://openshift.com. You will need some separate openshift accounts to run Tiller (the Helm server component), the OCD webhooks, and optionally the Slackbot. To do this you need to sign-up for multiple free accounts using email addresses and add them as [collaborators](https://blog.openshift.com/add-collaborators-openshift-online-pro-account/) to your premium account. 

All projects on the shared openshift clusters must have unique names. These instructions assume that "you-" is the prefix you add to your projects and that you start out with three: 

* `you-eng` - The engineering environment. This will hold tiller, the openshift builds and optionally the slackbot
* `you-staging` - The staging environment. This is where pre-live testing of code and configuration occurs. 
* `you-live` - The live environment. This is production environment. 

