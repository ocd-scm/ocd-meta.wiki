### Where’s the OCD Jenkins/alternative?

OCD is about continuous delivery of code you tag in git. You are free to use whatever continuous build and test system you want, with any branch and merge strategy you want. When you want to deploy then push a tag and OCD will do a release build. 

Note that OCD builds and tags with s2i. So you have a choice.  Do you have your continuous build use s2i or the stock language support of your favourite build engine. What is optimal very much depends on:

 1. What testing you do on the continuous build
 1. Which languages and frameworks you use and how much they abstract you from the OS
 1. How easy your chosen build tools make it to build and test using s2i images or matching runtime images. 

If you use Origin itself with Jenkins for continuous build it’s a no brainier to use s2i. If what you do is test API business logic on the continuous build using a high level language (java or php) and then need to deploy it to test with all the different mobile clients of your API then it depends on your chosen continuous build tool. Since all you do is test high level logic, not data and integrations in the build, making your build more like live depends on whether your build tool properly supports containers. 

Note that most good build tools are moving to “bring your own build image”. It’s very much the philosophy of OCD that there isn’t a single “CI+CD” that fits everyone. Using a “CI” there best integrate into your agile tools is optimal. Using a “CD” that runs from git and automated k8s delivery is optimal. You can mix and match and not have to compromise on a “one stop” solution that doesn’t quite fit exactly your ways if working. 

### Why no Dockerfile in your demo repositories?

Using a Dockerfile is an antipattern. It makes security patching framework code harder.  With `s2i` there is a clean separation of "the application code" and "the frameworks" that run it. Better yet you can bump the version of the frameworks that are running the code without making any changes to the application git repo. 

By way of example at uniqkey.eu there is a slack reminder to check for new patched versions of the latest php and node.js s2i images. A slackbot sees the reminder and checks what's available against whats in the openshift cluster. It output to the slack channel the upgrade commands. By applying the update once all the applications that are built using that image are automatically rebuilt immediately.

That seems to be a break the 