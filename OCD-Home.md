# Building

OCD implements this stojry for building:

> Given a developer wants to create a release of than application 
> When they push a git tag $TAG
> Then ocd-builder-webhook will trigger ocd-deployer to run an s2i container build
> And create a release of the deployment-values.yaml
> And will apply $TAG to the container image in the registry 

# Deploying

OCD implements this story for deploying:

> Given an application image with tag $TAG in the registry 
> and release $TAG of the deployment-values.yaml in app git repo
> and a pull request that changes the ocd-deployed configuration to deploy $TAG in the $ENV git repo
> When the pull request is merged to master
> Then the ocd-environment-webhook will pull deployment-values.yaml released with $TAG from the app git repo
> And pull the latest $ENV git repo 
> And run helm to upgrade the app 

# Managing Configuration 

OCD implements this story for managing configuration such as credentials:

> Given the developer has been told the git secret
> And has created a pull request to updated an encrypted file in the $ENV git repos 
> When they merge the pull request 
> Then the ocd-environment-webhook will decrypt the files in the $ENV repo
> And use helm to apply the update to $ENV
