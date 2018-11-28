# Building

OCD implements this story for building:

```
Given a developer wants to create a release of an application 
When they push a git tag $TAG
Then an OCD webhook will trigger ocd-deployer to run an s2i build
And will apply $TAG to the container image in the registry
```

The [s2i documentation](https://github.com/openshift/source-to-image/blob/master/README.md) has details of how to use official, community, or homemade s2i images to compile your application code. See the infrequently asked questions as to why s2i is preferred over a Dockerfile. 

Note that some teams might want to release automatically on merge of a PR to a branch. You can automate applying the tag using a githook. 

# Deploying

OCD implements this story for deploying:

```
Given an application image with tag $TAG in the registry 
and a pull request to have $TAG in the $ENV git repo
When they merge the pull request in the $ENV git repo 
Then the OCD webhook will checkout the $ENV git repo 
And run helm to upgrade the app
```

# Managing Configuration 

OCD implements this story for managing configuration such as 3rd party API credentials:

```
Given a developer wants to update the credentials within $ENV
And has created a pull request with a GPG encrypted credentials in the $ENV git repo
When they merge the pull request in the $ENV git repo 
Then an OCD webhook will checkout  the $ENV git repo 
And unencrypt the credentials 
And run helm to upgrade the secret in $ENV
```