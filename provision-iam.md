# Provision an IAM User

[AWS reference 2018 Jan 17](https://docs.aws.amazon.com/codedeploy/latest/userguide/getting-started-provision-user.html)
-   [x] Log into [AWS management console](https://aws.amazon.com/console/).
-   [x] Under `Security, Identity & Compliance`, choose `IAM`.

**Create a `CodeDeploy+EC2+S3` policy, if one doesn't exist:**
-   [x] In left rail navigation panel, choose `Policies`.
-   [x] Click `Create policy`.
-   [x] Click `JSON` and add the following definition to allow users in this group to deploy to a scalable EC2 platform and S3 storage:
```JSON
{
  "Version": "2012-10-17",
  "Statement" : [
    {
      "Effect" : "Allow",
      "Action" : [
        "autoscaling:*",
        "codedeploy:*",
        "ec2:*",
        "s3:*"
      ],
      "Resource" : "*"
    }
  ]
}
```
-   [x] Click `Review policy`.
-   [x] Set `Name:`, e.g., to `CodeDeploy+EC2+S3`.
-   [x] Click `Create policy`.

**Create a `deploy` permissions group, if one doesn't exist:**
-   [x] In left rail navigation panel, choose `Groups`.
-   [x] Click `Create New Group`.
-   [x] Assign a group name; e.g., `deploy`. Click `Next Step`.
-   [x] Attach the policy created above.  Click `Next Step`.
-   [x] Review and, if OK, click `Create Group`.

**Create the deploy uesr for this app:**
-   [x] In left rail navigation panel, choose `Users
-   [x] Click `Add user`.

    **On the `Add user` screen:**
    -   [x] Create a functional username; e.g., `{app_name}-deploy`.
    -   [x] Check `Programmatic access`.
    -   [x] Click `Next: permissions`.

    **On the `Set permissions for {user-name}` screen:**
    -   [x] Click `add user to group` if not already highlighted.
    -   [x] Check the `deploy` group created above.
    -   [x] Click `Next: Review`.

-   [x] On the `Review` screen, check the information. If OK, click `Create user`.
-   [x] **This is the only time you will have access to user keys.** Copy the access key ID and the secret access key (click `Show`) to a safe location; e.g., password manager.  **Do not store them in the repo!**
-   [x] Click `Close`.
