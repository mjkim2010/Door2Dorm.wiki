# Setup
## Launching an instance
First things first, you need an AWS account! Go to https://aws.amazon.com and enter the sign-in flow. Note that they require a credit card on file, but AWS has a [free tier](https://aws.amazon.com/free/?all-free-tier.sort-by=item.additionalFields.SortRank&all-free-tier.sort-order=asc) that should suffice for our project.

Once your account is set up, go to the [AWS management console](https://aws.amazon.com/console). Click on "Log in". In the "Build a solution" box, click on "Launch a virtual machine." This should take you through the process of creating an EC2 instance. EC2 is one of AWS's core services that allows us to rent compute time by the minute. Be sure to collect the first option (Amazon Linux 2 AMI) in order to not be charged. In Step 2, select `t2.micro`, which is also free tier eligible. Then, click the blue "Review and Launch" button in the bottom right and click "Launch" on the next page to get the instance up and running.

## Setting up security
Before we try to get the website running on EC2, we have to manage the security of our instance. By default, an EC2 instance is only accessible via port 22 (SSH). We need to add port 8000 (a standard HTTP port) in order for our website to accept requests. To do so, navigate to our EC2 instance. You can do so by clicking "Services" in the top navigation bar, then "EC2". Once on the EC2 Dashboard, click on "Instances" in the left navigation bar. Our newly created instance should appear in the table. Click on its ID, which should be something like `i-0d96fdfb205b61494`. 

Once we're on the instance summary page, click on "Security" in the tabs below (where "Details" is currently highlighted). Click on the security group, which should be of form `sg-long hex`. The security group controls which ports are accessible. 

On the Security Group page, click on "Edit inbound rules". Click "Add rule". 
- For "Type", put "Custom TCP".
- For "Port Range", put 8000.
- Click "Save Rules"

## Logging in and setting up `git`


 

In order to run the code on EC2, we pull the latest revision from Github using ``git pull``.

We then follow the instructions outlined in the [dispatcher view instructions](https://github.com/mjkim2010/Door2Dorm/wiki/Dispatcher-view), with the exception of replacing ``python3 manage.py runserver`` with ``python3 manage.py runserver 0.0.0.0:8000``.

We then navigate to the EC2 domain name, which will show the index page. Note that we must use http since we don't have https setup yet.