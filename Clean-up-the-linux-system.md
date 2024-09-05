# cleanup script alias function

Note: only for advanced users. 

This repository contains an alias script for cleaning up your linux systen. You can see the content of this script [here](https://github.com/lightblueseas/linuxstuff/blob/develop/src/main/resources/.tweak.sh). This script clean up all needed system temporary files that are not needed and also cleans up the boot section from obsolet kernels.

# Removing partial packages

The autoremove command removes packages that are installed as dependencies with the original package. To remove this packages type the  following command:

```shell
sudo apt-get autoremove
```
# Removing orphaned packages

You can remove orphaned packages with the command-line programm deborphan. If not installed you can install with following command:

```shell
sudo apt-get install deborphan
```
Now you can get rid of the orphaned packages with following command:

```shell
sudo deborphan | xargs sudo apt-get -y remove --purge
```

## GUI-Tool Stacer

Stacer is a tool with a graphical user interface, and it is pretty cool so you can try it out:

* [Stacer](https://oguzhaninan.github.io/Stacer-Web/)

A detailed blog for this topic you can find on following links:

 * [askubuntu.com](https://askubuntu.com/questions/657091/whats-the-good-way-to-clean-up-the-system-and-is-bleachbit-safe-on-ubuntu-14)
 * [How to clean Ubuntu safely](https://sites.google.com/site/easylinuxtipsproject/clean)