# Install and configure AWS CLI

[AWS CLI bundled installer reference 2018 Jan 19](https://docs.aws.amazon.com/cli/latest/userguide/awscli-install-bundle.html)

**Mac OS instructions:**

-   [ ] Verify the installed Python is v3.3 or higher:
```shell
$ python --version`
```
-   [ ] In root directory, download the AWS CLI bundled installer:
```shell
$ curl "https://s3.amazonaws.com/aws-cli/awscli-bundle.zip" -o "awscli-bundle.zip"
```
-   [ ] Unzip the package:
```shell
$ unzip awscli-bundle.zip
```
-   [ ] Run the executable:
```shell
$ sudo ./awscli-bundle/install -i /usr/local/aws -b /usr/local/bin/aws
```
> _Note 1:_ This generated errors with Anaconda Python v3.6.2. Available installations of Python can be found with this command:
> ```shell
> $ type -a python
> ```
> Mac OS X Python was located at `/user/bin/python`. Kick off the Python interpreter to see its version number:
> ```shell
> $ {path to a Python installation}
> ```
> An alternate command to use the AWS CLI bundled installer script with a specific Python installation is:
> ```shell
> $ sudo /usr/bin/python2.7 awscli-bundle/install -i /usr/local/aws -b /usr/local/bin/aws
> ```
> This worked OK with Mac OS X's Python v2.7.
> _Attention:_ Installation locations should be `/usr/local/bin` and **not** `/usr/bin`; the later is reserved for Apple-provided software.
>
> _Note 2:_ The installer installs the AWS CLI at `/usr/local/aws` and creates the symlink aws at the `/usr/local/bin` directory. Using the `-b` option to create a symlink eliminates the need to specify the install directory in the user's $PATH variable. This should enable all users to call the AWS CLI by typing `aws` from any directory.

-   [ ] Verify the AWS CLI is reachable from the command line:
```shell
$ aws --version
```
-   [ ] You may now delete the downloaded zip and installer:
```shell
$ rm awscli-bundle.zip
$ rm -fr awscli-bundle
```
