# Install Node.js on EC2 instance

Reference: [Setting up Node.js on EC2](https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/setting-up-node-on-ec2-instance.html)

-   [ ] Connect to the instance as `ec2-user` via SSH.

## Install and/or verify `nvm` version
-   [ ] Check that nvm` (node version manager) is installed and running the current version:
```shell
$ nvm --version
```
> If `nvm` is not installed:
> -   [ ] Use this `curl` instruction to install `nvm`. The script clones the `nvm` repository to `~/.nvm` and adds the source line to your profile (`~/.bash_profile`, `~/.zshrc`, `~/.profile`, or `~/.bashrc`).
> ```shell
> $ curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.8/install.sh | bash
> ```
> -   [ ] Active `nvm` with this command:
> ```shell
> $ . ~/.nvm/nvm.sh
> ```
> Verify the installation was successfull with this shell command:
> ```shell
> $ command -v nvm
> ```
> The output should be `nvm`.

When `nvm` is installed:
-   [ ] Verify the installed version of `nvm` against the current long term support (LTS) version at the [repo](https://github.com/creationix/nvm).
-   [ ] If not current, install the current version (automagically replaces anything already installed) by following the install instructions above.

## Install and/or verify `Node.js` version
[`Node.js` reference](https://nodejs.org/en/), which also gives the latest version number (v8.9.4 on 2018 Jan 23)<br/>
_Note:_ Installing `Node.js` also installs the `npm` node package manager.
-   [ ] Check that `Node.js` is installed and running the current version by typing:
```shell
$ node -e "console.log('Running Node.js ' + process.version)"
```
or
```shell
$ nvm current
```
You can also get a list of available LTS versions of `Node.js` with the command:
> ```shell
> $ nvm ls-remote --lts
>
> ```
