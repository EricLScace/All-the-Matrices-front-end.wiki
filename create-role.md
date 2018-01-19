# Create AWS Service Role for CodeDeploy

Reference: [AWS: Create a Service Role](https://docs.aws.amazon.com/codedeploy/latest/userguide/getting-started-create-service-role.html) 2018 Jan 19

-   [ ] Log in to the AWS Management Console.
-   [ ] Open the IAM console.
-   [ ] In the left rail navigation pane, click `Roles`.
-   [ ] Click `Create role`. The `Create Role` page opens.
-   [ ] Click `AWS Service` (probably highlighted by default).
-   [ ] Under `Choose the service that will use this role`, click `CodeDeploy`.
-   [ ] Under `Selectr your use case`, click `CodeDeploy` (if not already highlighted). Then click the `Next: Permissions` button. The `Attached permissions policy` page will open.
    > Optional: clicking `AWSCodeDeployRole` will open a new tab with a JSON enumeration of the policies for this default role.

-   [ ] Click the `Next: Review` button. The `Review` page opens.
-   [ ] Enter a role name; e.g., `CodeDeployServiceRole`.
-   [ ] Click the `Create Role` button.

If you want this service role to have permission to access all currently supported endpoints (i.e., Amazon service endpoinst such as `us-east-1`), you are finished. Otherwise see the reference above to edit the trust relationship policy.
