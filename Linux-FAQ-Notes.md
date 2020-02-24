# Linux FAQ Notes
## find out what program using sound
```
$ fuser -v /dev/snd/*
```
***
## Check Ubuntu GUI distribution version
### check if X11 installed
```
$ dpkg -l | grep xserver
```
### check gui packaged installed
```
$ dpkg -l | egrep -i "(kde|gnome|lxde|xfce|mint|unity|fluxbox|openbox)" | grep -v library
```
or
```
$ ls /usr/bin/*session egrep -i "(kde|gnome|lxde|xfce|mint|unity|fluxbox|openbox)"
```
***