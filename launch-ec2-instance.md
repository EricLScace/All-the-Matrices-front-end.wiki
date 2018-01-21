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
-   [ ] In a terminal window, verify the `.pem` file is not publicly viewable with the shell command `ls -l`. The response will be of form:
```shell
-r--------@ 1 EricScace  staff      1696 Jan 20 16:45 EC2-CodeDeploy-Instance.pem
```
If the permissions are not as shown above, change them with the shell command `chmod 400 EC2-CodeDeploy-Instance.pem`.
-   [ ] Close the pop-up by clicking the `Launch Instances` button. The `Launch Status` page opens.
-   [ ] Create a billing alert, if one does not yet exist for the account.
-   [ ] Click the ID for the launched instance(s) to see their states. Do not continue until all instances have been launched and passed all checks.

## Obtain the ECDSA key fingerprint of each instance.

The ECDSA key fingerprint will be used later when verifying a connection to that instance via SSH. One source for the key fingerprint is the system log for the instance:
-   [ ] At the end of the previous step, you should be in the EC2 dashboard's instance viewer. If not, navigate to the EC2 dashboard and click `Instances` in the left navigation pane.
-   [ ] Navigate through the menu tree structure near the top of the screen: Actions / Instance Settings / Get System Log. A pop-up shows the system log.
-   [ ] Near the bottom of the log (for a newly-started instance) will be an `Authorized keys…` section containing the fingerprints:
```shell
ec2: ##############…
ec2: -----BEGIN SSH HOST KEY FINGERPRINTS-----
ec2: 256 SHA256:… no comment (ECDSA)
ec2: 256 SHA256:… no comment (ED25519)
ec2: 2048 SHA256:… no comment (RSA)
ec2: -----END SSH HOST KEY FINGERPRINTS-----
ec2: ##############…
```
_Note:_ This system log information will be lost whenever the instance is restarted.

## Verify the CodeDeploy agent is running
References:
*   [Verify the AWS CodeDeploy agent for Amazon Linux is running](https://docs.aws.amazon.com/codedeploy/latest/userguide/codedeploy-agent-operations-verify.html#codedeploy-agent-operations-verify-linux) 2018 Jan 20
*   [Accessing AWS Linux instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html) 2018 Jan 20

Prerequisites from the EC2 instances dashboard:
-   [ ] instance ID;
-   [ ] public DNS name of the instance;
-   [ ] the IPv6 address, if one exists; and,
-   [ ] fully-qualified path name to the `.pem` file for the key pair assigned to the instance or execute the following shell commands from the `.pem` file's directory.

From a terminal window, execute the following steps to verify CodeDeploy agent is running:
-   [ ] Use SSH to connect to the instance; e.g.,
```shell
$ ssh -i "EC2-CodeDeploy-Instance.pem" ec2-user@ec2-18-216-16-9.us-east-2.compute.amazonaws.com
```
-   [ ] You may receive a warning:
```shell
The authenticity of host 'ec2-18-216-16-9.us-east-2.compute.amazonaws.com (18.216.16.9)' can't be established.
ECDSA key fingerprint is SHA256:… .
Are you sure you want to continue connecting (yes/no)?
```
Verify the fingerprint and, if correct, respond `yes`. The response should be of form:

```shell
Warning: Permanently added 'ec2-18-216-16-9.us-east-2.compute.amazonaws.com,18.216.16.9' (ECDSA) to the list of known hosts.

       __|  __|_  )
       _|  (     /   Amazon Linux 2 AMI
      ___|\___|___|

https://aws.amazon.com/amazon-linux-2/
[ec2-user@ip-172-31-46-34 ~]$
```
Note the SSH prompt from the instance in the last line above.
-   [ ] Run the command `sudo service codedeploy-agent status`.
-   [ ] If the command returns an error, the CodeDeploy agent is not installed. [Reinstall the agent from the command line.](https://docs.aws.amazon.com/codedeploy/latest/userguide/codedeploy-agent-operations-install-linux.html)
-   [ ] If the command returns a message like `error: No AWS CodeDeploy agent running`, the agemt service is not running. Start the agent with `sudo service codedeploy-agent start`. When that command completes, re-check the agent status again with `sudo service codedeploy-agent status`
-   [ ] If the command returns `The AWS CodeDeploy agent is running…`, all is good. Disconnect the SSH session with the command `exit` or Ctl-d. _Note:_ If the connection is flaky or stuck, one can force disconnection by typing three keystrokes: Return, tilde, period.
