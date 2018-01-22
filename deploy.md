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

## Preparation
-   [ ] [Prepare the revision for CodeDeploy.](./prepare-revision)
-   [ ] [Create the deployment](./create-deployment)

## Deploy
-   [ ] Verify the installed AWS CLI is the latest version: see the [GitHub release page](https://github.com/aws/aws-cli/releases) for the current version number.
    > Your installed version can be determined from the shell command
    > ```shell
    > $ aws --version
    > ```
    > Upgrade an installed versions of AWS CLI with the shell command
    > ```shell
    > $ pip install awscli --upgrade --user
    > ```
