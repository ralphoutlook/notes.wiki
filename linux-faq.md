# Linux FAQ
### [chroot + overlay ](https://github.com/ralphoutlook/notes/wiki/chroot-overlay)
### [How to clear the APT cache](https://github.com/ralphoutlook/notes/wiki/clear-apt-cache)
### [log your command output](https://github.com/ralphoutlook/notes/wiki/log-your-command-output)
### find out what program using sound
```
$ fuser -v /dev/snd/*
```
***
### Check Ubuntu GUI distribution version
check if X11 installed
```
$ dpkg -l | grep xserver
```
check gui packaged installed
```
$ dpkg -l | egrep -i "(kde|gnome|lxde|xfce|mint|unity|fluxbox|openbox)" | grep -v library
```
or
```
$ ls /usr/bin/*session egrep -i "(kde|gnome|lxde|xfce|mint|unity|fluxbox|openbox)"
```
***