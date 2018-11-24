Managing Environment Variables (Env Vars)

With [12 factor](http://12factor.net) apps we store environment variables in the environment. OCD lets you manage them through git and deploy them using helm charts run on a webhook. 

There are actually three types of env vars
 
- “Regular env vars”. With OCD we store them as yaml in git and deploy them using the ocd-configmap helm chart. They can then be referenced by the ocd-deployer to mount them as env vars in the deployed apps.
- “Secret env vars”. With OCD we store them as yaml in git and deploy them using the ocd-secret helm chart. They can then be referenced by the ocd-deployer to mount them as env vars in the deployed apps.
- “Static env vars” that don’t vary by openshift project (kubernetes namespace). These are rare. An example might be flags that configure library code to be able to run within containers environment. The recommendation is to “bake these” into the image. With s2i you can overload the `run` script in your app code git repo to export these env vars then call the default run script. 