# initial install of ubuntu os with usefull tools for development

### Install clip it. You do that with the following command:

```shell
sudo apt-get update && sudo apt-get install clipit
```
For configuration of clipit see [here](https://github.com/lightblueseas/linuxstuff/issues/6)

### Install zsh: You do that with the following command:
```shell
sudo apt install zsh
```
+ Verify that zsh is installed:
```shell
zsh --version
```
+ Set zsh as your default shell.
```shell
chsh -s $(which zsh)
```
+ Verify that zsh set as your default shell. 
```shell
echo $SHELL
```
if this gives /bin/bash out than you have to log out from ubuntu or reboot and login again. 
The first time you open the zsh shell the following screen is shown:

```shell
This is the Z Shell configuration function for new users,
zsh-newuser-install.
You are seeing this message because you have no zsh startup files
(the files .zshenv, .zprofile, .zshrc, .zlogin in the directory
~).  This function can help you with a few settings that should
make your use of the shell easier.

You can:

(q)  Quit and do nothing.  The function will be run again next time.

(0)  Exit, creating the file ~/.zshrc containing just a comment.
     That will prevent this function being run again.

(1)  Continue to the main menu.

(2)  Populate your ~/.zshrc with the configuration recommended
     by the system administrator and exit (you will need to edit
     the file by hand, if so desired).
```
Make your choice and the zsh will start.

You can verify again that zsh is set as your default shell.
 
```shell
echo $SHELL
```
this should be the output: 
/usr/bin/zsh

A detailed install description of zsh is on this link https://github.com/robbyrussell/oh-my-zsh/wiki/Installing-ZSH.

### Install git
```shell
sudo apt-get install git
```
Create the git directory and change to it. 
```shell
mkdir ~/git && cd git
```
Make sure that your file ~/.gitconfig have the appropriate configuration. To see what is the current configuration is execute the following command:

```shell
git config --list
```
If the is no user section specified add one for commiting appropriate commits.

### Install of Oh-My-Zsh

You can now install Oh-My-Zsh with the command-line either `curl` or `wget`.

#### via curl

```shell
sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"
```

#### via wget

```shell
sh -c "$(wget https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh -O -)"
```

A detailed install description of Oh-My-Zsh is on this link [github.com/robbyrussell/oh-my-zsh](https://github.com/robbyrussell/oh-my-zsh)


### Install java jdk

[Install java jdk](https://github.com/lightblueseas/linuxstuff/wiki/Install-java-jdk)

### Install maven

```shell
sudo apt-get install maven
```

### Create default directories 

Now you can create directories for useful IDE's. You do that with the following command:
```shell
mkdir ~/ides && mkdir ~/ides/eclipse && mkdir ~/ides/netbeans && mkdir ~/ides/jedit && mkdir ~/ides/androidstudios
```

Create directories for workspaces(wss), tmp, apps and development(dev). You do that with the following command:
```shell
mkdir ~/wss && mkdir ~/dev  && mkdir ~/dev/servers && mkdir ~/tmp && mkdir ~/apps
```
## Install IDE's

### Install jedit

To install jedit download the java installer from jedit.org. The link for version 5.3.0 is [http://sourceforge.net/projects/jedit/files/jedit/5.3.0/jedit5.3.0install.jar/download](http://sourceforge.net/projects/jedit/files/jedit/5.3.0/jedit5.3.0install.jar/download)

For install plugins DO NOT USE the integrated plugin manager. I downloaded once from the plugin manager and many plugins does not load. So download every plugin that you really need manually.

### Install netbeans

For install netbeans you have to download the os indipendent zip file. Than you can install it to the appropriate directory ~/ides/netbeans/ and any servers(like glassfish or tomcat) to the the appropriate directory ~/dev/servers

```shell
sudo apt-get install netbeans
```

## Install nice editors

There are some editors that i install on my ubuntu installation. One of them is geany. You do that with the following command:
```shell
sudo apt-get install geany
```
## related links

* [Lubuntu install official](https://help.ubuntu.com/community/Lubuntu/Boot_Install_Login)