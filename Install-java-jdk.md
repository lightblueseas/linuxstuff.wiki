# Overview

For install the java jdk you have to add a repository. This is the ppa:webupd8team/java. You do that with the following command:

```shell
sudo add-apt-repository ppa:webupd8team/java

```
No you can update:

```shell
sudo apt-get update

```

## JDK 8 install

For install the JDK 8 and set to default you have to execute the following command:
```shell
sudo apt-get install oracle-java8-installer
sudo apt-get install oracle-java8-set-default
```

A detailed install description of install jdk8 on ubuntu is on this link  [webupd8.org jdk8](http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html)

## JDK 9 install
For install the JDK 9 and set to default you have to execute the following command:
```shell
sudo apt-get install oracle-java9-installer
sudo apt-get install oracle-java9-set-default
```

A detailed install description of install jdk9 on ubuntu is on this link [webupd8.org jdk9](http://www.webupd8.org/2015/02/install-oracle-java-9-in-ubuntu-linux.html)

## JDK higher then version 9 install

A detailed install description of install jdk higher then version 9 on ubuntu is on this link [digitalocean.com install jdk](https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-on-ubuntu-18-04)

# Set JAVA_HOME

There are several options to set JAVA_HOME on linux but the prefered options is to set it in the file 'etc/environment' as described [here](https://askubuntu.com/questions/175514/how-to-set-java-home-for-java)

```shell
JAVA_HOME="/usr/lib/jvm/java-8-oracle"
```
You can write this line to the file 'etc/environment' from the shell console and display the content for review with the following commands:

```shell
sudo awk 'BEGIN{ printf "JAVA_HOME=\"/usr/lib/jvm/java-8-oracle\"" >> "/etc/environment"  }'
awk '1' /etc/environment
```
The same effect as above have the following commands:
```shell
sudo echo "JAVA_HOME=/usr/lib/jvm/java-8-oracle" >> /etc/environment
source /etc/environment
```
Now check if the environment variable JAVA_HOME is correctly set review with the following command:
```shell
echo $JAVA_HOME
```