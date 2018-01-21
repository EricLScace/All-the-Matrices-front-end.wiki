# Prepare Revision for AWS CodeDeploy

## References:
*   [Plan a Revision for AWS CodeDeploy](https://docs.aws.amazon.com/codedeploy/latest/userguide/application-revisions-plan.html) 2018 Jan 20
*   [Add an AppSpec File for an EC2/On-Premises Deployment](https://docs.aws.amazon.com/codedeploy/latest/userguide/application-revisions-appspec-file.html) 2018 Jan 20


## Prepare revision
-   [ ] Run `grunt deploy` on the `development` branch to pack the site  into the `gh-pages` branch. Fix any errors.
-   [ ] When Grunt completes successfully,  checkout the `gh-pages` branch.

**If this is the first deployment, create an AppSpec file for an EC2 deployment:**
-   [ ] Create `appspec.yml` to the `gh-pages` root directory.
-   [ ] Copy in the following template (tailored for this site):
```yaml
version: 1.0
os: linux
# During the Install deployment lifecycle event (which occurs between the
#   BeforeInstall and AfterInstall events), copy the specified files
#   in "source" starting from the root of the revision's file bundle
#   to "destination" on the Amazon EC2 instance.
# Specify multiple "source" and "destination" pairs if you want to copy
#   from multiple sources or to multiple destinations.
# If you are not copying any files to the Amazon EC2 instance, then remove the
#   "files" section altogether. A blank or incomplete "files" section
#   may cause associated deployments to fail.
files:
  - source:
    destination:
  - source:
    destination:
```

> _Note:_ This striped-down template does not include:
> *   permissions assignments to files being copied to the EC2 instance.
> *   scripts to run during various lifecycle events of the deployment.

-   [ ] Modify the template:
    -   [ ] Update revision number.

-   [ ] Commit the changes.
-   [ ] Push the commit.
