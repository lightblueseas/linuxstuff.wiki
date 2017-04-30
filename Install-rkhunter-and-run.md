This is a quick description how to install rkhunter and run.

You can install rkhunter with the following command:
```
sudo apt-get install rkhunter
```

When installed you can check for update of rkhunter with the following command:
```
sudo apt-get install rkhunter
```

After this you can run a check for rootkit and suspect files with the following command:
```
sudo rkhunter --check --pkgmgr dpkg
```
and after that
```
sudo rkhunter -c
```
for check all the system.

A detailed description is [here](https://www.digitalocean.com/community/tutorials/how-to-use-rkhunter-to-guard-against-rootkits-on-an-ubuntu-vps) and [here in german language](https://wiki.ubuntuusers.de/rkhunter/)