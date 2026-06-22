# AWS Auto Scaling with CloudWatch & SNS Alerts
## Problem Statement:
Traditional server-based systems fail under sudden traffic spikes because infrastructure capacity is fixed. Manual scaling is slow, error-prone, and expensive. This project eliminates that problem using AWS-native automation.

## Solution Architecture:
![](/img/Screenshot%202026-06-13%20230541.png)

### Flow:


1.Traffic hits EC2 instances, CPU rises
2.CloudWatch monitors CPUUtilization triggers alarm at >70% for 2 minutes

3.Alarm simultaneously:

    Triggers Auto Scaling policy → new EC2 instance launches
    Publishes to SNS topic → admin receives email



4.New instance boots with Apache pre-configured via user data
5.When CPU drops below 30%, scale-in policy removes excess instances



## AWS Services Used:



| Service            | Purpose                                           |
| ------------------ | ------------------------------------------------- |
| EC2                | Web server instances                              |
| Launch Template    | Defines instance configuration and startup script |
| Auto Scaling Group | Manages fleet size (Min: 1, Desired: 2, Max: 3)   |
| CloudWatch Alarm   | CPU threshold monitoring                          |
| SNS                | Email notification fanout                         |
| Security Group     | Network access rules                              |

## Step 1: Create an SNS Topic for Email Notifications

1.1  Go to AWS Console → SNS → Topics → Create topic
1.2  Type: Standard, Name: cpu-alert-topic
1.3  Click Create topic
1.4  Click Create subscription:

    Protocol: Email
    Endpoint: your email address


1.5  Check your inbox and confirm the subscription


![](/img/1%20(3).png)

## Step 2: Create a Launch Template
This defines what each new EC2 instance looks like when Auto Scaling launches it.

2.1 Go to EC2 → Launch Templates → Create launch template
2.2 Fill in:

- Name: web-server-template
- AMI: Amazon Linux 2 (free tier)
- Instance type: t2.micro
- Key pair: select or create one
- Security group: allow HTTP (80) and SSH (22)


2.3 Under Advanced details → User data, paste a startup script:

    #!/bin/bash
    yum update -y
    yum install -y httpd
    systemctl start httpd
    systemctl enable httpd
    echo "<h1>Auto Scaled Instance: $(hostname)</h1>" > /var/www/html/index.html
2.4 Click Create launch template

![](/img/2%20(3).png)

## Step 3: Create an Auto Scaling Group (ASG)

3.1 Go to EC2 → Auto Scaling Groups → Create Auto Scaling Group
3.2 Name: web-asg
3.3 Select the launch template you just created
3.4 Choose your VPC and at least 2 subnets (different AZs)
3.5 Set capacity:

    Minimum: 1
    Desired: 1
    Maximum: 3


3.5 Skip load balancer for now (or attach one if you have it)
3.6 Click Create Auto Scaling Group

![](/img/3%20(4).png)

## Step 4: Create a CloudWatch Alarm for High CPU

4.1 Go to CloudWatch → Alarms → Create alarm
4.2 Click Select metric → EC2 → By Auto Scaling Group
4.3 Find web-asg → select CPUUtilization
Configure:

    Threshold: Greater than 70%
    Period: 1 minute (or 5 min for less sensitivity)


4.4 Under Actions:

    In alarm: Add notification → select cpu-alert-topic


4.5 Name it: high-cpu-alarm
4.6 Click Create alarm
![](/img/4%20(4).png)
## Step 5: Attach Scaling Policy to the ASG

5.1 Go back to your Auto Scaling Group → Automatic scaling tab
5.2Click Create dynamic scaling policy
5.3 Policy type: Simple scaling
Fill in:

- Name: scale-out-on-cpu
- CloudWatch alarm: high-cpu-alarm
- Action: Add 1 instance
- Cooldown: 300 seconds (prevents rapid scaling loops)


5.4 Click Create
![](/img/5%20(4).png)

## Step 6: Simulate a CPU Spike to Test
SSH into your EC2 instance and run:

    bash# Install stress tool
    sudo yum install -y stress

    Spike CPU to 100% for 5 minutes
    stress --cpu 80 --io 4 --vm 2 --vm-bytes 128M --timeout 10s
What to watch:

- CloudWatch → your alarm turns red (In Alarm)
- Check your email — you'll get an SNS notification
- EC2 → Instances → a new instance launches automatically
- After load drops, the instance count goes back to minimum (if you add a scale-in policy)


Click Create
![](/img/6%20(4).png)
![](/img/8%20(4).png)
created new EC@-instance:
![](/img/11%20(4).png)


## Step 7 : Add a Scale-In Policy
To also terminate instances when CPU drops back down:

7.1 In the ASG → Automatic scaling → Create another policy
7.2 Create a second CloudWatch alarm: CPU less than 30% for 10 minutes
7.3 Action: Remove 1 instance, cooldown: 300 seconds
![](/img/9%20(4).png)
![](/img/10%20(4).png)
![](/img/7%20(4).png)
