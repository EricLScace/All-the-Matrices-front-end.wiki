# Prepare Revision for AWS CodeDeploy

Revision preparation for AWS deployment includes:
1.   Preparing the site's code base for deployment.
1.   Adding an AppSpec file.
1.   Bundling the code base and AppSpec into an archive file.

## References:
*   [Plan a Revision for AWS CodeDeploy](https://docs.aws.amazon.com/codedeploy/latest/userguide/application-revisions-plan.html) 2018 Jan 20
*   [Add an AppSpec File for an EC2/On-Premises Deployment](https://docs.aws.amazon.com/codedeploy/latest/userguide/application-revisions-appspec-file.html) 2018 Jan 20
*   [Conceptual overview of AppSpec files](https://docs.aws.amazon.com/codedeploy/latest/userguide/application-specification-files.html) 2018 Jan 21
*   [AppSpec file reference manual](https://docs.aws.amazon.com/codedeploy/latest/userguide/reference-appspec-file.html) 2018 Jan 21

## Prepare code base
-   [ ] Run `grunt deploy` on the `development` branch to pack the site  into the `gh-pages` branch. Fix any errors.

## Create/update the AppSpec file in the `aws-codedeploy` branch
-   [ ] If one does not exist, create a directory `html` to use later for the archive.
-   [ ] Create/edit a `.gitignore` file to include the line
```text
html
```
This prevents the `html` directory from being stored in the repo. If the rebase from `gh-pages` imported any other files that should not be included in the zip archive (and, thus, in this branch), include their names in the `.gitignore`.

_First-time creation of an AppSpec file for an EC2 instance deployment:_
-   [ ] Create `appspec.yml` in the `html` directory.
-   [ ] Copy in the following template (tailored for this site):
```yaml
version: 1.0.0           # Set the version number.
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
#
# Copy the html.zip archive into /var/www. When unzipped, it will create
#   the /var/www/html/ directory, which is the standard Linux website directory
#   structure.
files:
  - source: /html.zip
    destination: /var/www/
# Permissions section (if needed).
# Hooks section (if needed).
```
**Warning!** Spacing between lines and before/after each word is critical. See the AppSpec file reference manual and [YAML specifications](http://www.yaml.org/) for details.

  > _Note:_ This striped-down template does not include:
  > *   permissions assignments to files being copied to the EC2 instance.
  > *   scripts to run during various lifecycle events of the deployment.

_Update of AppSpec file after the first attempt:_
-   [ ] Update appspec.yml:
    -   [ ] Update revision number.
    -   [ ] Verify there are no YAML linter errors.

## Create archive & push to GitHub
-   [ ] Move the other files needed by the site (e.g., `index.html`, `favicon.ico`, and `public/`) into the `html` directory.
-   [ ] Zip up the directory with the shell command:
```shell
$ zip -r -X html.zip html
```
_Note:_ The `-X` switch prevents Mac-specific files such as .DS_store from inclusion in the archive.
-   [ ] Commit the changes.
-   [ ] Push the commit.
