# Create Automatic Deployments from GitHub

Reference:
*   [Deploying from GitHub](https://docs.aws.amazon.com/codedeploy/latest/userguide/integrations-partners-github.html#github-deployment-steps) 2018 Jan 21
*   [Create a Deployment](https://docs.aws.amazon.com/codedeploy/latest/userguide/deployments-create.html)

-   [ ] The first time, use AWS Console in order to give AWS CodeDeploy permission to access the GitHub repo. At the moment only the root administrator has all needed rights to create a deployment. Log into AWS Console as the root administrator. _Note:_ Future deployments can be automated as soon as the GitHub branch changes.
-   [ ] Under `Developer Tools`, click to open `CodeDeploy`. An introduction to CodeDeploy page opens.
-   [ ] Click the `Get started now` button. The `Step 1: Get started` page opens.
-   [ ] Click the `Custom deployment` radio button, then click the `Skip Walkthrough` button. The `Create application`form opens.

## Create the application (first time only)
-   [ ] Set `Application name` to `All-the-Matrices`.
-   [ ] Set `Compute Platform` to `EC2/On-premises`.
-   [ ] Set `Deployment group name` to `production` (or `test` if creating a test environment).
-   [ ] Select the `In-place deployment` button.
-   [ ] Under `Environment configuration`, select the `Amazon EC instances` tab.
-   [ ] In the `Tag group 1` form, for the first row, set `Key` to `Name` and `value` to `CodeDeploy`. You should see the correct number of instances that will receive this deployment at the end of this row, and underneat in the `Matching Instances` section.
-   [ ] In the `Deployment configuration` section, set the `Deployment configuration` to `CodeDeployDefault.OneAtATime`.
-   [ ] In the `Rollbacks` section, select `Roll back when a deployment fails`.
-   [ ] In the `Service role` section, select `arn:aws:iam::825406368491:role/CodeDeployServiceRole`.
-   [ ] Click the `Create application` button. A congratulatory message appears.

## Deploy a new revision (first time)
-   [ ] On the `Applications / All-the-Matrices`page, under `Deployment groups`, select the group to receive the revision; e.g., `production`.
-   [ ] Click the `Actions` button and select `Deploy new revision`. The `Create deployment` page opens.
-   [ ] For `Repository type`, select `My application is stored in GitHub`.
-   [ ] Under the `Connect to GitHub` section, fill in the GitHub account name.
-   [ ] Click the `Connect to Github` button. A new window `Authorize AWS CodeDeploy…` appears.
-   [ ] Click the `Authorize aws-codesuite` button.
-   [ ] Enter the GitHub account password and click the `Confirm password` button.
-   [ ] For `Repository Name`, enter the GitHub user name, forward slash, and this repo's name; i.e., `EricLScace/All-the-Matrices-front-end`.
-   [ ] For `Commit ID`, enter the commit to be deployed.
-   [ ] Under `Content options`, click the `Overwrite the content` radio button.
-   [ ] Click the `Deploy` button.

## Configure for auto-deployment from Github
