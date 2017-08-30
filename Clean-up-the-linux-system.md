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

A detailed blog for this topic you can find on following links:

 * [askubuntu.com](https://askubuntu.com/questions/657091/whats-the-good-way-to-clean-up-the-system-and-is-bleachbit-safe-on-ubuntu-14)
 * [How to clean Ubuntu safely](https://sites.google.com/site/easylinuxtipsproject/clean)