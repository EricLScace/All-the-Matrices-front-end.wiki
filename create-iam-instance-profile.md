# Create IAM Instance Profile for a CodeDeploy EC2 Instance

Reference: [Create an IAM Instance Profile for Your Amazon EC2 Instances (Console)](https://docs.aws.amazon.com/codedeploy/latest/userguide/getting-started-create-iam-instance-profile.html#getting-started-create-iam-instance-profile-console) 2018 Jan 19

-   [ ] Log in to the AWS Management Console.
-   [ ] Open the IAM console.

**Create a CodeDeploy EC2 Instance IAM policy**
-   [ ] In the left rail navigation pane, click `Policies`. The policies page opens.
-   [ ] Click the `Create policy` button. The `Create policy` page opens.
-   [ ] Click the JSON tab.
-   [ ] Paste the following into the policy document box:
```JSON
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Action": [
                "s3:Get*",
                "s3:List*"
            ],
            "Effect": "Allow",
            "Resource": "*"
        }
    ]
}
```

-   [ ] Click the `Review policy` button. The `Review policy` page opens.
-   [ ] In the `Name` box, enter an appropriate name; e.g., `CodeDeploy-EC2-Permissions`.
-   [ ] Click the `Create policy` button. The policy is created.

**Assign the EC2 instance IAM policy to the CodeDeploy EC2 Instance Profile role**
-   [ ] In the left rail navigation pane, click `Roles`.
-   [ ] Click the `Create role` button. The `Create role` page opens.
-   [ ] Click `AWS service` if not already highlighted by default.
-   [ ] Under `Choose the service that will use this role`, click `EC2`.
-   [ ] Under `Select your use case`, click `EC2`.
-   [ ] Click the `Next: Permissions` button. The `Attach permissions policies` page opens.
-   [ ] Scroll or search for the newly-created policy name (e.g., `CodeDeploy-EC2-Permissions`) and click to check its box.
-   [ ] Click the `Next: Review` button. The `Review` page opens.
-   [ ] Assign a `Role name`; e.g., `CodeDeploy-EC2-Instance-Profile`.
-   [ ] Click the `Create role` button.
