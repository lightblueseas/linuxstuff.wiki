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