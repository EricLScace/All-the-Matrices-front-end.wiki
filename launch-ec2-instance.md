# Launch EC2 Instance(s)

_Note:_ This version launches a single production instance for All the Matrices.

Reference: [Create an EC2 Instance for CodeDeploy](https://docs.aws.amazon.com/codedeploy/latest/userguide/instances-ec2-create.html)

- [ ] Log in to the AWS Management Console as the CodeDeploy-authorized user (created earlier in the prerequisites).
- [ ] Under `Services` click `EC2`. The `EC2 resources` page opens.
- [ ] Click the `Launch Instance` button. The `Step 1: Choose an Amazon Machine Image (AMI)` page opens.
- [ ] Click the `Select` button for Amazon Linux 2 LTS Candidate AMI. See [Instance Types](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-types.html) for more details on choices. The `Step 2: Choose an Instance Type` page appears.
- [ ] If not selected by default, click the general purpose `t2.micro`. Click the gray `Next: Configure Instance Details` button.
