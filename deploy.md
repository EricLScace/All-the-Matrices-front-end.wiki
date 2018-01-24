# Deployment checklist

References:
*   [Building scalable web apps on AWS](https://www.airpair.com/aws/posts/building-a-scalable-web-app-on-amazon-web-services-p1) tutorial 2018 Jan 21

## Prerequisites
-   [ ] Open an AWS account. Activate multi-factor authentication.
-   [ ] [Provision an IAM User.](./provision-iam)
-   [ ] [Install and configure AWS CLI.](./install-*•aws-cli)
-   [ ] [Create an AWS service role for CodeDeploy.](./create-service-role)
-   [ ] [Create an IAM Instance Profile for CodeDeploy EC2 instance(s).](./create-iam-instance-profile)
-   [ ] [Launch EC2 Instance(s).](./launch-ec2-instance)
-   [ ] [Install Node.js on the EC2 instance](./install-nodejs)
-   [ ] Create an AWS machine instance (AMI) of an EC2 CodeDeploy server with Node.js. **later**

## Preparation, first deployment, auto-deployment
-   [ ] [Prepare the revision for CodeDeploy.](./prepare-revision)
-   [ ] [Create automatic deployments from GitHub](./create-auto-deployment)
