Read
static rendering - enzyme
shallow mounting - enzyme
full mounting - enzyme
snapshot testing
deploying react apps to aws cloudfront
ci in react/aws

I read through all of the required reading, but it seems to be mostly technical- so it is tough to summarize. I've included key points below: 


Most tutorials on deploying React applications to AWS will walk you through setting up your infrastructure using the AWS console. 

Snapshot tests are a very useful tool whenever you want to make sure your UI does not change unexpectedly.

A similar approach can be taken when it comes to testing your React components. Instead of rendering the graphical UI, which would require building the entire app, you can use a test renderer to quickly generate a serializable value for your React tree.

Infrastructure as Code (IaC) systems solve these problems by providing a means to provision infrastructure through the use of machine-readable configuration files.