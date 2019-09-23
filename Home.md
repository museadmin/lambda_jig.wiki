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

## Profile Selector
The plugin adds an AWS profile selector that reads through your AWS profiles in ~/.aws.config and presents them in a pop up menu in the bottom right-hand side of the IDE status bar:

![AWS Profile Selector](https://github.com/museadmin/common-images/blob/master/lambda_jig/aws-toolkit-profile-selector.png)

On selection of a profile, you are prompted for your MFA token, assuming you've taken care to add MFA to your user's profiles...

![Was STS token Prompt](https://github.com/museadmin/common-images/blob/master/lambda_jig/aws-toolkit-auth-token-prompt.png)

## AWS Explorer
Once you have authenticated, you have access to the AWS Explorer:

![AWS Lambda Explorer](https://github.com/museadmin/common-images/blob/master/lambda_jig/aws-toolkit-lambda-explorer.png)

This allows you to list all of the Lambdas available on AWS in your Account / Region. If you have the option to "Jump to Source" as shown below, that means that you have the lambda available in the repo you are working on. If this option is greyed out, then it means that you are looking at a version that only exists on the remote server.

![AWS Lambda Explorer - Jump to Source](https://github.com/museadmin/common-images/blob/master/lambda_jig/aws-toolkit-jump-to-source.png)

---

Development using the toolkit
Most lambda developers require these features in an IDE:
1. Debugging and Running Code under development
2. Deployment to the target environment
3. SCM to manage the code

The PyCharm and the AWS Toolkit take care of points 2 + 3 but will not allow you to step through the code hosted remotely on AWS.

![AWS Toolkit - Update Remote function Code](https://github.com/museadmin/common-images/blob/master/lambda_jig/aws-toolkit-update-function.png)

You can download and install the [AWS Serverless Application Model](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-reference.html) to run the code locally, thereby enabling you to step through the code in debug mode. Nice, but to be honest, it seems like a really complicated and big deal to do so.

I don't want to throw the baby out with the bathwater here, it might be worthwhile setting this up if you have particularly complex lambda code or such, but I doubt it. The toolkit achieves this local running by allowing you to define the "context" and "event" objects in the same format configuration files as used by AWS CloudFormation.

Like I said, doable, but at this point I decided to look at rolling my own simpler solution.
I'll leave you to decide which approach you would prefer for yourself. If you want to go with the toolkit, it is extensively documented online and perhaps you would be kind enough to update this post with your findings!

---

# Development using the Makefile

## My Requirements

I took a look at what exactly it was that I required from a development environment for writing lambdas and came up with the following lists:

Must Haves:
* Local build of deployment archive
* Deploy archive to AWS from within IDE
* Update lambda code from within IDE
* Run remote lambda from within IDE
* Run locally in normal / debug mode from within IDE
* Delete remote lambda from within IDE

Nice to Haves:
* AWS Lambda explorer from within IDE

## Lambda Requirements

The lambda itself only requires a few things to run locally on your laptop within an IDE such as PyCharm or IntelliJ:

### AWS Objects
* Context
* Event

### AWS Resources
* Access to the SDK of choice
* AWS Authentication - If hitting the SDK...

You can of course mock the objects passed to the lambda, while access to the SDK is as easy from your laptop as it is from within a lambda running on AWS.

So why lock ourselves down to a specific IDE and a complicated setup, when we can mock these objects and use a makefile to automate the build and deploy tasks?

In this post, I use both approaches, with the Makefile enhancing the AWS Toolkit features.

## The Event Object

While this is not a tutorial on lambda development, it is worth noting that the triggering event passes a JSON object to the lambda. In Python terminology, this is expressed as a "dict" object. It can be mocked very simply by implementing it in a Python file and importing it into the lambda handler.

```
"""
A mock-up of an AWS event as supplied for the Hello World event
"""

event = {
    "key1": "value1",
    "key2": "value2",
    "key3": "value3"
}
```

The above is a mock of the Hello World event as supplied by AWS in the dashboard

![Test Event for Hello World Lambda](https://github.com/museadmin/common-images/blob/master/lambda_jig/aws-hello-world-test-event-in-dashboard.png)

You can derive the content of the mock you require by either:
* Creating a lambda to pretty print the event it is passed. Then configure the service trigger you are using to trigger the lambda and then capture the JSON. This approach might be good if you really need live data examples.
* Going into the lambda dashboard and via the "Configure test events" menu item, create a new event of the type you require. You can then copy the JSON body from the pop up form like so:

![AWS Lambda Dashboard - Test Event Dialogue](https://github.com/museadmin/common-images/blob/master/lambda_jig/test-event-dialogue.png)

### Importing the Mocks

We only want to import the mocks when running locally, not when we are on the platform, so we import them from within a __main__ code block at the foot of the file:

```
# Everything in __main__ block is ignored by AWS as it is only
# called when run from the command line.
if __name__ == "__main__":

    # Imported here to prevent import from within AWS lambda
    import mock_context
    import mock_event

    # Create an event and context mock
    te = mock_event.event
    tc = mock_context.MockContext()

    # Wrap the call to the lambda in a print statement
    print(f'Lambda result is: {lambda_handler(te, tc)}')
```

As you can see from the code comments, all of the code within the 

`if __name__ == "__main__":`

block is only run when called from the command line, or when run from within the IDE. AWS safely ignores this code.

We can leverage this behaviour to provide a simple mechanism for running the code locally and passing in our mocked objects, while allowing AWS to pass in the real event and context objects when called on the platform.

So if our lambda code looks like this:

```

def lambda_handler(event, context):
    return event.get("key1")
```

then the handler will receive the mock event dict when run locally, and the real event dict when run on the platform, returning the value of key1 from each respectively.

The event, being a Python dictionary, is an object with a number of public methods:

```
Event method: clear
Event method: copy
Event method: fromkeys
Event method: get
Event method: items
Event method: keys
Event method: pop
Event method: popitem
Event method: setdefault
Event method: update
Event method: values
```

As you can see, the Python dict object has a get() method we can leverage, so we don't need to provide one in our mock.

## The Context Object

### Public Methods

The context object meanwhile is object of type:
* local - (<class 'mock_context.MockContext'>)
* remote - (<class 'bootstrap.LambdaContext'>)

This class contains a raft of private methods and two public methods:

```
Context method: get_remaining_time_in_millis
Context method: log
```

The method **get_remaining_time_in_millis()** can be called to get the amount of time left before the lambda times out, while the call to **log()** can be leveraged to write to the CloudWatch logs, although any print statement within the lambda will do the same thing, and with better formatting.

### Context Public Properties

```

Context property (aws_request_id)
Context property (client_context)
Context property (function_name)
Context property (function_version)
Context property (identity)
Context property (invoked_function_arn)
Context property (log_group_name)
Context property (log_stream_name)
Context property (memory_limit_in_mb)
```

[See the AWS docs](https://docs.aws.amazon.com/lambda/latest/dg/python-context-object.html) for a comprehensive description of the context object.

To mock the context, we need to create a class module like so:

```
class MockContext:
    """
    A class to simulate a Lambda context

    Excludes mobile app fields
    """

    def __init__(self):
        self.aws_request_id = 'a3de505e-f16b-42f4-b3e6-bcd2e4a73903'
        self.client_context = None
        self.function_name = 'lambda_handler'
        self.function_version = 1
        self.identity = None
        self.invoked_function_arn = \
            f'arn:aws:lambda:eu-west-2:410954063198:function:lambda_handler:{self.function_version}'
        self.log_group_name = 'log:group:name'
        self.log_stream_name = 'log:stream:name'
        self.memory_limit_in_mb = 128

    @staticmethod
    def get_remaining_time_in_millis():
        return 1234567890

    @staticmethod
    def log(message):
        print(message)
```

All of the properties mocked above are optional. As long as the mock returns what you need for your code then it is sufficient to the task.

## Authentication

It's all well and good being able to run the lambda locally on your machine, but if it wants to hit the SDK for your language of choice you will need to be able to authenticate with AWS at run time.

How you achieve this will depend on your IDE, but with JetBrains IDE's like PyCharm and IntelliJ, you can do this by setting the AWS session tokens as environment variables from within a run config:

![Pycharm Run Config - Environment Vars](https://github.com/museadmin/common-images/blob/master/lambda_jig/run-config-environment-vars.png)


