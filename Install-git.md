### Install git

# ubuntu and debian style linux

```shell
sudo apt-get install git
```

# manjaro

```shell
sudo pacman -S git
```

Create the git directory and change to it. 
```shell
mkdir ~/dev && mkdir ~/dev/git && cd ~/dev/git
```
Make sure that your file ~/.gitconfig have the appropriate configuration. To see what is the current configuration is execute the following command:

```shell
git config --list
```
If the is no user section specified add one for commiting appropriate commits.
