# Welcome to the lambda_jig wiki!
---

There are many tutorials on writing AWS Lambdas, so I won't try to reproduce them here. This article will concentrate more on the tools available for writing them in the JetBrains IDEs – PyCharm and IntelliJ, although the examples will be from PyCharm exclusively. Then, having pointed out that these tools can be quite buggy, I will introduce a way of implementing your own tools to update and deploy lambdas via a simple Makefile that utilises the AWS CLI under the hood. 

This approach has the added advantage of not being IDE specific, so you should be able to leverage the approach for any IDE you are using for one of the supported languages.
Lambdas are a very popular choice for writing event driven code in a "Serverless" fashion. i.e. Code that is not permanently installed on an instance, but is instead loaded on demand by AWS in response to a specific event. 

This article assumes that you're familiar with writing AWS Lambdas, and are just interested in doing so more efficiently than writing them via the simple editor interface in the Lambda Dashboard:


