# OCD Overview

OCD is an optionated automation toolkit for continuous deployment of applications and configuration onto [Origin Community Distribution of Kubernetes "OKD"](https://www.okd.io) and it's commercial derivatives. It targets full automation of:

 * Building a tagged container image into the Origin registry automatically when a git tag is applied to the application git repo. 
 * Deploying tagged container images and their configuration automatically when a git tag is applied to the environment git repo.
 * Deploying secrets and configmaps that are encrypt in git that are automatically decrypted and installed when a when a git tag is applied to the environment git repo.

OCD provides webhooks that pattern match on git release events (tag push events or manual releases). It doesn't have any opinions about how you develop code with git, which git server you use, nor which continuous build tool or service you use to automate testing of your code. 

Under the bonnet, OCD uses [Helmfile](https://github.com/roboll/helmfile) with some generic charts that are optimised for running 12factor.net style webapps and microservices. Helm and Helmfile are also very good at running databases and other fussy deployments. You can run the OCD scripts on Hemefile hooks along with your own arbitrary scripts to deploy anything you like on arbitrary Kubernetes distributions that support Helm.

The following sections describes what OCD does as user stories.  

## Building

OCD implements this story for building:

```
Given a developer wants to create a release of an application 
When they create a release tag $TAG of the code that matches a regular expression
Then an OCD webhook will trigger and run an s2i build
And will apply $TAG to the built container image within the registry
```

See the [ocd-builder](https://github.com/ocd-scm/ocd-builder/blob/master/README.md) repo.

The [s2i documentation](https://github.com/openshift/source-to-image/blob/master/README.md) has details of how to use official, community, or homemade s2i images to compile your application code. See the [infrequently asked questions](https://github.com/ocd-scm/ocd-meta/wiki/Infrequently-Asked-Questions) as to why s2i is preferred over a Dockerfile. 

Note that some teams might want to release automatically on merge of a PR to a branch. You can automate applying the tag using a githook. 

## Deploying

OCD implements this story for deploying:

```
Given an application image with tag $TAG in the registry 
And a pull request to have $TAG in the $ENV git repo
When they merge the pull request in the $ENV git repo 
Then the OCD webhook will checkout the $ENV git repo 
And run helm to upgrade the app
```

See [ocd-environment-webhook](https://github.com/ocd-scm/ocd-environment-webhook).

## Managing Configuration 

OCD implements this story for managing configuration such as 3rd party API credentials:

```
Given a developer wants to update the credentials within $ENV
And has created a pull request with a GPG encrypted credentials in the $ENV git repo
When they merge the pull request in the $ENV git repo 
Then an OCD webhook will checkout  the $ENV git repo 
And unencrypt the credentials 
And run helm to upgrade the secret in $ENV
```

See [ocd-environment-webhook](https://github.com/ocd-scm/ocd-environment-webhook).