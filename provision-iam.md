# Provision an IAM User

[AWS reference 2018 Jan 17](https://docs.aws.amazon.com/codedeploy/latest/userguide/getting-started-provision-user.html)
-   [ ] Log into [AWS management console](https://aws.amazon.com/console/).
-   [ ] Under `Security, Identity & Compliance`, choose `IAM`.

**Create a `CodeDeploy+EC2+S3` policy, if one doesn't exist:**
-   [ ] In the left rail navigation panel, choose `Policies`.
-   [ ] Click `Create policy`.
-   [ ] Click `JSON` and add the following definition to allow users in this group to deploy to a scalable EC2 platform and S3 storage:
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
-   [ ] Click `Review policy`.
-   [ ] Set `Name:`, e.g., to `CodeDeploy+EC2+S3`.
-   [ ] Click `Create policy`.

**Create a `deploy` permissions group, if one doesn't exist:**
-   [ ] In left rail navigation panel, choose `Groups`.
-   [ ] Click `Create New Group`.
-   [ ] Assign a group name; e.g., `deploy`. Click `Next Step`.
-   [ ] Attach the policy created above.  Click `Next Step`.
-   [ ] Review and, if OK, click `Create Group`.

**Create the deploy user for this app:**
-   [ ] In left rail navigation panel, choose `Users
-   [ ] Click `Add user`.

    **On the `Add user` screen:**
    -   [ ] Create a functional username; e.g., `{app_name}-deploy`.
    -   [ ] Check `Programmatic access`.
    -   [ ] Click `Next: permissions`.

    **On the `Set permissions for {user-name}` screen:**
    -   [ ] Click `add user to group` if not already highlighted.
    -   [ ] Check the `deploy` group created above.
    -   [ ] Click `Next: Review`.

-   [ ] On the `Review` screen, check the information. If OK, click `Create user`.
-   [ ] **This is the only time you will be able to access user keys.** Copy the access key ID and the secret access key (click `Show`) to a safe location; e.g., password manager.  **Do not store them in the repo!**
-   [ ] Click `Close`.
-   [ ] Return to the IAM overview page, if you are not there already after the previous step.
-   [ ] In the left rail navigation panel, choose `Users`. A list of users, including the one just created, appears.
-   [ ] Click on the just-created user's name. A `Summary` page opens.
-   [ ] Click the `Security credentials` tab.
-   [ ] On the `Console password` row, click the pencil icon. A pop-up appears. Create an initial user password and activate multi-factor authentication.
