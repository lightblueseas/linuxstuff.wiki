# initial install of ubuntu os with usefull tools for development

### Install copyq. 

[install copyq](https://github.com/lightblueseas/linuxstuff/wiki/Install-copyq)

### Install zsh: 

[install zsh](https://github.com/lightblueseas/linuxstuff/wiki/Install-zsh)

### Install git

[Install git](https://github.com/lightblueseas/linuxstuff/wiki/Install-git)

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

[install java jdk](https://github.com/lightblueseas/linuxstuff/wiki/Install-java-jdk)

### Install maven

[install maven](https://github.com/lightblueseas/linuxstuff/wiki/Install-maven)

### Create default directories 

[creation of default directories](https://github.com/lightblueseas/linuxstuff/wiki/Create-default-directories)

## Install IDE's

### Install jedit

To install jedit download the java installer from jedit.org. Here is the link for the [latest jedit version](https://sourceforge.net/projects/jedit/files/latest/download)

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