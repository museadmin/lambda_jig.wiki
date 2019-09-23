# Welcome to the lambda_jig wiki!
---

There are many tutorials on writing AWS Lambdas, so I won't try to reproduce them here. This article will concentrate more on the tools available for writing them in the JetBrains IDEs – PyCharm and IntelliJ, although the examples will be from PyCharm exclusively. Then, having pointed out that these tools can be quite buggy, I will introduce a way of implementing your own tools to update and deploy lambdas via a simple Makefile that utilises the AWS CLI under the hood. 

This approach has the added advantage of not being IDE specific, so you should be able to leverage the approach for any IDE you are using for one of the supported languages.
Lambdas are a very popular choice for writing event driven code in a "Serverless" fashion. i.e. Code that is not permanently installed on an instance, but is instead loaded on demand by AWS in response to a specific event. 

This article assumes that you're familiar with writing AWS Lambdas, and are just interested in doing so more efficiently than writing them via the simple editor interface in the Lambda Dashboard:

![Dashboard Lambda Editor](https://github.com/museadmin/common-images/blob/master/lambda_jig/lambda-dashboard.png)

While the lambda dashboard does allow you to edit the code and run it, it lacks the sophistication and debugging features of a proper IDE. All of the content in this post refers to an open source project of mine that implements a demo lambda.

This small project uses these files:

```

lambda_jig$ tree
.
├── Makefile
├── README.md
├── images
│   ├── function_list.png
│   ├── run_in_pycharm.png
│   ├── run_test.png
│   ├── test_button.png
│   └── test_event.png
├── requirements.txt
└── src
    ├── lambda_function.py
    ├── mock_context.py
    ├── mock_event.py
    └── test_lambda.py
```
---

# The AWS Toolkit Plugin for JetBrains IDEs

The AWS Toolkit is a plugin available in the JetBrains IDEs, PyCharm and IntelliJ. It can be installed via Preferences - Plugins:

![AWS Toolkit in the plugins repository](https://github.com/museadmin/common-images/blob/master/lambda_jig/aws-toolkit-plugin.png)

