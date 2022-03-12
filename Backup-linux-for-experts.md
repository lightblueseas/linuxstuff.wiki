If you hard-disk where Ubuntu is installed isn't too big, you can try booting from a live cd (any linux distro will do) and running:
```shell
    dd if=/dev/sda of=/path/to/external/hardisk/mybackupfile
```
This makes a backup of your whole hard-disk, not just Ubuntu, and it'll also do all the empty bytes, but it's the only solution I can think of. To restore the backup, use:
```shell
  dd if=/path/to/external/harddisk/mybackupfile of=/dev/sda
```

Solution took from [askubuntu.com](https://askubuntu.com/a/80717/761394)