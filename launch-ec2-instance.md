# Launch EC2 Instance(s)

_Note:_ This version launches a single production instance for All the Matrices.

Reference: [Create an EC2 Instance for CodeDeploy](https://docs.aws.amazon.com/codedeploy/latest/userguide/instances-ec2-create.html)

-   [ ] Log in to the AWS Management Console. _Note:_  The CodeDeploy-authorized user (created earlier in the prerequisites) is _not_ authorized to launch IAM instances; he can only deploy into existing instances. Reference: [Permissions to launch EC2 instances and assign their roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-ec2.html).
-   [ ] Under `Services` click `EC2`. The `EC2 resources` page opens.
-   [ ] Click the `Launch Instance` button. The `Step 1: Choose an Amazon Machine Image (AMI)` page opens.
-   [ ] Click the `Select` button for Amazon Linux 2 LTS Candidate AMI. See [Instance Types](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-types.html) for more details on choices. The `Step 2: Choose an Instance Type` page appears.
-   [ ] If not selected by default, click the general purpose `t2.micro`. Click the gray `Next: Configure Instance Details` button. The `Step 3: Configure Instance Details` page opens.
-   [ ] Set the `IAM role` to `CodeDeploy-EC2-Instance-Profile`.
-   [ ] Under `Enable termination protection`, check the `Protect against accidental termination` option.
-   [ ] Click to expand `Advanced Details`.
-   [ ] Under `User data`, verify `as text` radio button is chosen (default). Insert the following:
```shell
#!/bin/bash
yum -y update
yum install -y ruby
cd /home/ec2-user
curl -O https://aws-codedeploy-us-east-2.s3.amazonaws.com/latest/install
chmod +x ./install
./install auto
```
Consult the list of [regional CodeDeploy resource kit bucket names](https://docs.aws.amazon.com/codedeploy/latest/userguide/resource-kit.html#resource-kit-bucket-names) for the correct bucket root to use in the curl script line above..
-   [ ] Click the gray `Next: Add Storage` button. The `Step 4: Add Storage` page opens.
-   [ ] No changes are needed on this page. Click the gray `Next: Add Tags` button. The `Step 5: Add Tags` page opens.
-   [ ] Click the `add a name tag` link. For the key `Name`, enter `CodeDeploy` in the `Value` box.
-   [ ] Click the gray `Next: Configure Security Group` button. The `Step 6: Configure Security Group` page opens. Reference: [Recommended AWS security practices](https://aws.amazon.com/articles/tips-for-securing-your-ec2-instance/)
-   [ ] For SSH admin access, modify the source by selecting `my IP` from the drop-down list.
-   [ ] For user access, click the `Add Rule` button and choose `HTTPS` from the list.
-   [ ] Click `Review and Launch` button. The `Step 7: Review Instance Launch` page opens.
-   [ ] Make no changes. Click the `Launch` button. The `Select an existing key pair or create a new key pair` pop-up appears.
-   [ ] If you have an existing, appropriate key pair, choose it. Otherwise, select `Create a new key pair` and assign it a name; e.g., `EC2-CodeDeploy-Instance`; then click the gray `Download Key Pair` button. A `.pem` file will be downloaded; store this file in an appropriate place and keep a backup.
-   [ ] Close the pop-up by clicking the `Launch Instances` button. The `Launch Status` page opens.
-   [ ] Create a billing alert, if one does not yet exist for the account.
-   [ ] Click the ID for the launched instance(s) to see their states. Do not continue until all instances have been launched and passed all checks.

## Verify the CodeDeploy agent is running
Reference: [Verify the AWS CodeDeploy agent for Amazon Linux is running](https://docs.aws.amazon.com/codedeploy/latest/userguide/codedeploy-agent-operations-verify.html#codedeploy-agent-operations-verify-linux)

Prerequisites from the EC2 dashboard:
*   instance ID
*   public DNS name of the instance
*   fully-qualified path name to the `.pem` file for the key pair assigned to the instance.
