# Removing partial packages

To remove packages that are not needed you can run following command:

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