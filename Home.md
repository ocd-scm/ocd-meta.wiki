# Building

OCD implements this story for building:

```
Given a developer wants to create a release of an application 
When they push a git tag $TAG
Then ocd-builder-webhook will trigger ocd-deployer to run an s2i build
And will apply $TAG to the container image in the registry
```

The [s2i documentation](https://github.com/openshift/source-to-image/blob/master/README.md) has details of how to use official, community or roll-your-own s2i images to compile your application code.

# Deploying

OCD implements this story for deploying:

```
Given an application image with tag $TAG in the registry 
and a pull request to configire ocd-deployer to deploy $TAG in the $ENV git repo
When the pull request is merged to master
Then the webhook will download yaml with $TAG from the app git repo
And pull the latest $ENV git repo 
And run helm to upgrade the app using the yaml
```

# Managing Configuration 

OCD implements this story for managing configuration such as credentials:

```
Given the developer has been told the git secret
And has created a pull request to updated an encrypted file in the $ENV git repos 
When they merge the pull request 
Then the ocd-environment-webhook will decrypt the files in the $ENV repo
And use helm to apply the update to $ENV
```