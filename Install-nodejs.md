First add NodeSource PPA.

To use version Node.js v5.x:

```sh
# Using Ubuntu
curl -sL https://deb.nodesource.com/setup_5.x | sudo -E bash -
sudo apt-get install -y nodejs
```
# Fixing npm permissions

For a detailed description follow this [link](https://docs.npmjs.com/getting-started/fixing-npm-permissions).

We will change the permission to npm's default directory:

```sh
sudo chown -R $(whoami) $(npm config get prefix)/{lib/node_modules,bin,share}
```

Note: If you get error that node_modules folder not exists you can create it.
```sh
sudo mkdir -p $(npm config get prefix)/lib/node_modules
sudo chown -R $(whoami) $(npm config get prefix)/{lib/node_modules,bin,share}
```
# Changing the npm's default directory to another directory

create a directory in your home directory:
```sh
mkdir ~/.npm-global
```
Tell npm to use the new directory:
```sh
npm config set prefix '~/.npm-global'
```
Export the bin directory by inserting following line in your ~/.profile:

```sh
export PATH=~/.npm-global/bin:$PATH
```
Update with:
```sh
source ~/.profile
```