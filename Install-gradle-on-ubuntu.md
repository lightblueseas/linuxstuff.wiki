# preconditions

In order to install gradle on ubuntu you need sudo privileges.

* First you have to install the JDK. [Install java jdk](https://github.com/lightblueseas/linuxstuff/wiki/Install-java-jdk)

* Download gradle release in the user temp folder:
```shell
wget https://services.gradle.org/distributions/gradle-5.5.1-all.zip -P ~/tmp
```
Now we can extract the zip file in the `/opt/gradle` directory:
```shell
sudo unzip -d /opt/gradle ~/tmp/gradle-5.5.1-all.zip
```
Check that the gradle files are extracted:
```shell
ls -al /opt/gradle/gradle-5.5.1
```

The output should look similar like the following:
```shell
drwxr-xr-x  9 root root   4096 Feb  1  1980 .
drwxr-xr-x  3 root root   4096 Jul 27 11:08 ..
drwxr-xr-x  2 root root   4096 Feb  1  1980 bin
drwxr-xr-x  5 root root   4096 Feb  1  1980 docs
-rw-r--r--  1 root root 163129 Feb  1  1980 getting-started.html
drwxr-xr-x  2 root root   4096 Feb  1  1980 init.d
drwxr-xr-x  3 root root   4096 Feb  1  1980 lib
-rw-r--r--  1 root root  55261 Feb  1  1980 LICENSE
drwxr-xr-x  2 root root   4096 Feb  1  1980 media
-rw-r--r--  1 root root    802 Feb  1  1980 NOTICE
drwxr-xr-x 45 root root   4096 Feb  1  1980 samples
drwxr-xr-x 86 root root   4096 Feb  1  1980 src
```
# Set environment variable GRADLE_HOME and add to PATH

There are several options to set environment variables on linux but the prefered option is to set it in the file 'etc/environment' 
```shell
sudo echo "GRADLE_HOME=\"/opt/gradle/gradle-5.5.1\"" >> /etc/environment
source /etc/environment
```
Now we have to configure the PATH environment variable to include the Gradle bin directory. Therefore we create a new shell file named gradle.sh inside of the /etc/profile.d/ directory.
```shell
sudo vi /etc/profile.d/gradle.sh
```
insert the following:
```shell
export PATH=${GRADLE_HOME}/bin:${PATH}
```
write and quit with `:wq!`. The gradle.sh will be sourced by the next shell start.