To stop and start EC2 instances at regular intervals using Lambda, do the following:

Create a custom AWS Identity and Access Management (IAM) policy and execution role for your Lambda function.

Create Lambda functions that stop and start your EC2 instances.

Test your Lambda functions.

[Create EventBridge rules that trigger your function on a schedule](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-create-rule-schedule.html).

Note: You can also [create rules that trigger on an event that takes place in your AWS account](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-create-rule.html).

 

Create an IAM policy and execution role for your Lambda function

[Create an IAM policy using the JSON policy editor](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_create.html#access_policies_create-json-editor). Copy and paste the following JSON policy document into the policy editor:



{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:*:*:*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ec2:Start*",
        "ec2:Stop*"
      ],
      "Resource": "*"
    }
  ]
}
2. [Create an IAM role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-service.html#roles-creatingrole-service-console) for Lambda.

Important: When attaching a permissions policy to Lambda, make sure that you choose the IAM policy you just created.

 

Create Lambda functions that stop and start your EC2 instances

In the [AWS Lambda console](https://console.aws.amazon.com/lambda/), choose Create function.

Choose Author from scratch.

Under Basic information, add the following:
For Function name, enter a name that identifies it as the function used to stop your EC2 instances. For example, "StopEC2Instances".
For Runtime, choose Python 3.9.
Under Permissions, expand Change default execution role.
Under Execution role, choose Use an existing role.
Under Existing role, choose the IAM role that you created.

Choose Create function.

Under Code, Code source, copy and paste the following code into the [editor pane in the code editor](https://docs.aws.amazon.com/lambda/latest/dg/foundation-console.html#code-editor) ( lambda_function). This code stops the EC2 instances that you identify.

Example function code—stopping EC2 instances

 



import boto3
region = 'us-west-1'
instances = ['i-12345cb6de4f78g9h', 'i-08ce9b2d7eccf6d26']
ec2 = boto3.client('ec2', region_name=region)

def lambda_handler(event, context):
    ec2.stop_instances(InstanceIds=instances)
    print('stopped your instances: ' + str(instances))
 

Important: For region, replace "us-west-1" with the AWS Region that your instances are in. For instances, replace the example EC2 instance IDs with the IDs of the specific instances that you want to stop and start.

6. Choose Deploy.

7. On the Configuration tab, choose General configuration, Edit. Set Timeout to 10 seconds and then select Save.

Note: [Configure the Lambda function settings](https://docs.aws.amazon.com/lambda/latest/dg/resource-model.html) as needed for your use case. For example, if you want to stop and start multiple instances, you might need a different value for Timeout and Memory.

8. Repeat steps 1-7 to create another function. Do the following differently so that this function starts your EC2 instances:

In step 3, enter a different Function name than the one you used before. For example, "StartEC2Instances".
In step 5, copy and paste the following code into the editor pane in the code editor ( lambda_function):

Example function code—starting EC2 instances



import boto3
region = 'us-west-1'
instances = ['i-12345cb6de4f78g9h', 'i-08ce9b2d7eccf6d26']
ec2 = boto3.client('ec2', region_name=region)

def lambda_handler(event, context):
    ec2.start_instances(InstanceIds=instances)
    print('started your instances: ' + str(instances))
Important: For region and instances , use the same values that you used for the code to stop your EC2 instances.

Test your Lambda functions

In the [AWS Lambda console](https://console.aws.amazon.com/lambda/home), choose Functions.

Choose one of the functions that you created.

Select the Code tab.

In the Code source section, select Test.

In the Configure test event dialog box, choose Create new test event.

Enter an Event name. Then, choose Create.

Note: You don't need to change the JSON code for the test event—the function doesn't use it.

8. Choose Test to run the function.

9. Repeat steps 1-6 for the other function that you created.

Tip: You can [check the status of your EC2 instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-system-instance-status-check.html#viewing_status) before and after testing to confirm that your functions work as expected.

Create EventBridge rules that trigger your Lambda functions

Open the [Eventbridge console](https://console.aws.amazon.com/events/).

Select Create rule.

Enter a Name for your rule, such as "StopEC2Instances". You can optionally enter a Description.

In Define pattern, select Schedule.

Do either of the following:

For Fixed rate of, enter an interval of time in minutes, hours, or days.
For Cron expression, enter an expression that tells Lambda when to stop your instances. For information on expression syntax, see [Schedule expressions for rules](https://docs.aws.amazon.com/AmazonCloudWatch/latest/events/ScheduledEvents.html).
Note: Cron expressions are evaluated in UTC. Make sure that you adjust the expression for your preferred time zone.

The cron expression which used to stop every Thursday at 6PM IST is 30 12 ? * 5 2022

6. In Select targets, choose Lambda function from the Target drop-down menu.

7. For Function, choose the function that stops your EC2 instances.

8. Scroll down and then select Create.

9. Repeat steps 1-8 to create a rule to start your EC2 instances. Do the following differently:

Enter a name for your rule, such as "StartEC2Instances".
(Optional) Enter a Description, such as "Starts EC2 instances every morning at 7AM."
In step 5, for Cron expression, enter an expression that tells Lambda when to start your instances.

The cron expression which used to start every Thursday at 10AM IST is 30 4 ? * 5 2022
In step 7, for Function, choose the function that starts your EC2 instances.

 

Above is the process to stop and start the EC2 server. Now major task is to run shell commands whenever server starts. 

Fallow the below process:

Connect to EC2 server with ssh

Go to /var/lib/cloud/scripts/per-boot/

create a .sh file with the script that you want to run after server reboot

Stop the server

That’s it! Configurations are finished. EventBridge will start the server on your scheduled time. Immediately shell script which specified in /var/lib/cloud/scripts/per-boot/ will be executed.