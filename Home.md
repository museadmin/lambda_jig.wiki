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

these will then be exported into the session every time you run the config in normal or debug mode from the toolbar:

![Pycharm Run Config - Selector](https://github.com/museadmin/common-images/blob/master/lambda_jig/run-profile-selector.png)

#### Tech Tip:

It's a pain that the default timeout for a role in AWS is one hour. That soon flies by and constantly updating the run config with new tokens gets old really fast. To avoid this you can extend the timeout in the IAM dashboard for the role you are using:

![AWS Session Timeout](https://github.com/museadmin/common-images/blob/master/lambda_jig/aws-max-session-duration.png)

Then in your ~/.aws/config file set the max duration for the role:

```
[profile ds-sandbox]
duration_seconds=28800
source_profile=master
region=eu-west-2
role_arn=arn:aws:iam::nnnnnnnnnnnnnn:role/SANDBOX-NONPROD-ACCOUNT-ADMIN-ROLE
mfa_serial=arn:aws:iam::nnnnnnnnnnnnnn:mfa/bradley.atkins@bjss.com
```

Now you can work on the lambda for 8 hours straight without interruption, like a real coder... 

---

# The Lambda Function

The lambda function contains the actual code that will run. 

```
"""
A Lambda that can be run / debugged locally while developing
in an IDE
"""
from __future__ import print_function
import boto3


def use_sdk():
    """
    Describe any ec2 volumes in the target environment to prove
    we can use the boto3 SDK from within the lambda handler.
    Authentication is achieved by setting the AWS credentials in a run config:
    AWS_SESSION_TOKEN=
    AWS_SECRET_ACCESS_KEY=
    AWS_ACCESS_KEY_ID=
    """
    print('VOLUMES -------------------------------------')
    ec2 = boto3.client('ec2')
    for volume in ec2.describe_volumes()['Volumes']:
        print(f"Volume found: {volume['VolumeId']}")


def logging(context):
    """
    Use the context log() method instead of printing directly
    :param context: class
    :return:
    """
    print('LOGGING -------------------------------------')
    print("INFO: Logging from inside the lambda_handler")
    context.log('INFO: Using the context logger method')
    print('\n')


def show_context(context):
    """
    Print out the public methods and object type of the context
    :param context: class
    """
    print('CONTEXT -------------------------------------')
    print(f'Context is object of type ({type(context)})')
    methods = [method_name for method_name in dir(context)
               if callable(getattr(context, method_name))]
    for method in methods:
        print(f'Context method: {method}')

    for attr in context.__dict__:
        print(f'Context property ({attr})')
    print('\n')


def show_event(event):
    """
    Print out the public methods and object type of the event
    :param event: dict
    """
    print('EVENT ---------------------------------------')
    print(f'Event is an object of type ({type(event)})')
    methods = [method_name for method_name in dir(event)
               if callable(getattr(event, method_name))]
    for method in methods:
        print(f'Event method: {method}')
    print('\n')


def lambda_handler(event, context):
    """
    The Lambda Handler called by AWS or the simulator.

    This function is the entry point for your Lambda Code

    :param event: dict passed by the triggering event
    :param context: Get metadata about this function, see -
        https://docs.aws.amazon.com/lambda/latest/dg/python-context-object.html
    :return: Whatever it is you want to return from your Lambda
    """

    # Print out the event and context attributes and methods
    show_event(event)
    show_context(context)
    logging(context)
    use_sdk()

    print('\nRESULT -------------------------------------')

    return event.get("key1")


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

### Running from within the IDE

You can run or debug from within the lambda file by clicking on the green arrow in the gutter next to the __main__ block.

Note that the prompt to run 'lambda_handler' refers to the name of the run config, not the function:

![Pycharm - Run Debug Selector](https://github.com/museadmin/common-images/blob/master/lambda_jig/run-debug.png)

If you went down the route of implementing the AWS SAM library, then you can also run it by clicking on the lambda symbol in the gutter and using the context menu:

![Run the AWS Lambda via SAM](https://github.com/museadmin/common-images/blob/master/lambda_jig/run-debug-lambda.png)

But as discussed, that's beyond the scope of this post.

---

# Unit tests

You can add unit tests for the lambda, if appropriate, using the python unit test library:

```
import unittest
import mock_context
import mock_event
import lambda_function


class TestStringMethods(unittest.TestCase):
    """
    Example unit test framework asserts against the context simulator
    """
    def setUp(self):
        self.cntxt = mock_context.MockContext()
        self.event = mock_event.event
        self.ver = self.cntxt.function_version
        self.lambda_function = lambda_function

    def test_function_name(self):
        self.assertEqual(self.cntxt.function_name, 'lambda_handler')

    def test_function_version(self):
        self.assertEqual(self.ver, 1)

    def test_invoked_function_arn(self):
        self.assertEqual(
            self.cntxt.invoked_function_arn,
            f'arn:aws:lambda:eu-west-2:410954063198:function:lambda_handler:{self.ver}'
        )

    def test_lambda(self):
        self.assertEqual(
            self.lambda_function.lambda_handler(self.event, self.cntxt),
            'value1'
        )


if __name__ == '__main__':
    unittest.main()
```

---

## Using the home grown solution

As I mentioned earlier, the plugin can be a little buggy and complex to setup for local running. When I first came to use it in earnest, AWS rolled out a broken version and I had to look for another solution to building and deploying the lambda function. Looking under the hood at what the AWS plugin is doing, it became apparent that you could do the same thing with a simple Makefile:

```
make tasks
        ---------------------------------------
        Lambda Template Default Make Task List:
        ---------------------------------------
        build: Delete existing local Lambda package and build new one.
        clean: Delete existing local Lambda package.
        deliver_nonprod: Deliver the lambda handler and zip to ../nonprod dir
        deliver_prod: Deliver the lambda handler and zip to ../prod dir
        install: Create a Python3 virtual environment.
        lambda_delete: Delete the Lambda from the AWS account.
        lambda_deploy: Deploy the Lambda to the AWS account.
        lambda_get_function_configuration: retrieve the configuration from AWS.
        lambda_update_function_code: Update just the code on AWS, not the configuration.
        tasks: Display this list of tasks.
        test: Run the unit tests
        ---------------------------------------
```

The makefile takes care of:

**Deploying:**
* Deploy the lambda to AWS account
* Delete the lambda on the remote AWS account
* Retrieve the function configuration
* Update the code on the AWS account without affecting the config

**Local Build:**
* Copy the lambda dependencies to a packaging directory and create the zip archive expected by AWS
* Delete the above

**Test:**
* Run your unit tests

**Delivery:**
* In our project we deliver the finished lambda and its dependencies into our SCN repository as a copy of the lambda and a zipped archive of the lambda and its dependencies. This is achieved by the deliver_* tasks when code complete. You can alter this code to suite your own repo.

### The Makefile

The make file will call out to the AWS CLI assuming it is installed and you have exported your session credentials into the current shell.

```
# Name the lambda will be known as in AWS. If you change it then
# change the lambda function file to match
PROJECT = lambda_function
#  If changing this handler name then change the handler
# function name to match. You shouldn't need to though.
FUNCTION = lambda_handler
# Set the runtime
RUNTIME = 'python3.7'

# ------------- ARN of execution role -------------
LAMBDA_ROLE = arn:aws:iam::nnnnnnnnnnnnn:role/lambda-role

# ------------- Basic settings -------------
# Description as appears in AWS
DESCRIPTION = "My Demo Description"
# Region to deploy lambda
AWS_REGION = eu-west-2
# Memory to allocate to lambda
MEMORY = 128
# Timeout in seconds
TIMEOUT = 15

# ------------- Local directories for development -------------
NONPROD = ../../nonprod
PACKAGE = ./package
PACKAGE_TMP = ./package/tmp
PROD = ../../prod


# Tasks
build: clean build_package_tmp zip

build_package_tmp:
   mkdir -p $(PACKAGE_TMP)
   pip freeze > requirements.txt
   pip install -r requirements.txt -t $(PACKAGE_TMP)
   cp -a ./src/* $(PACKAGE_TMP)

clean:
   rm -rf ./package/*

# Copy the lambda handler and zip archive to our non prod directory
deliver_nonprod:
   cp $(PACKAGE_TMP)/$(PROJECT).py $(NONPROD)
   cp $(PACKAGE)/$(PROJECT).zip $(NONPROD)

# Copy the lambda handler and zip archive to our prod directory
deliver_prod:
   cp $(PACKAGE_TMP)/$(PROJECT).py $(PROD)
   cp $(PACKAGE)/$(PROJECT).zip $(PROD)

# Delete the Lambda from the AWS account
lambda_delete:
   aws lambda delete-function \
      --region $(AWS_REGION) \
      --function-name $(FUNCTION)

# Deploy the Lambda to the AWS account
lambda_deploy:
   aws lambda create-function \
       --description $(DESCRIPTION) \
      --region $(AWS_REGION) \
      --function-name $(FUNCTION) \
      --zip-file fileb://./package/$(PROJECT).zip \
      --role $(LAMBDA_ROLE) \
      --handler $(PROJECT).$(FUNCTION) \
      --runtime $(RUNTIME) \
      --timeout $(TIMEOUT) \
      --memory-size $(MEMORY)

# Retrieve the configuration from AWS
lambda_get_function_configuration:
   aws lambda get-function-configuration \
      --function-name $(FUNCTION)

# Update just the code on AWS, not the configuration
lambda_update_function_code:
   aws lambda update-function-code \
      --function-name $(FUNCTION) \
      --zip-file fileb://./package/$(PROJECT).zip

tasks:
   @echo "    ---------------------------------------"
   @echo "    Lambda Template Default Make Task List:"
   @echo "    ---------------------------------------"
   @echo "    build: Delete existing local Lambda package and build new one."
   @echo "    clean: Delete existing local Lambda package."
   @echo "    deliver_nonprod: Deliver the lambda handler and zip to ../nonprod dir"
   @echo "    deliver_prod: Deliver the lambda handler and zip to ../prod dir"
   @echo "    lambda_delete: Delete the Lambda from the AWS account."
   @echo "    lambda_deploy: Deploy the Lambda to the AWS account."
   @echo "    lambda_get_function_configuration: Retrieve the configuration from AWS."
   @echo "    lambda_update_function_code: Update just the code on AWS, not the configuration."
   @echo "    tasks: Display this list of tasks."
   @echo "    test: Run the unit tests"
   @echo "    ---------------------------------------"

test:
   python src/test_lambda.py

zip:
   cd $(PACKAGE_TMP) && zip -r ../$(PROJECT).zip .
```

Hopefully you will find this as useful as I do...