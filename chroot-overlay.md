
mount root filesystem to overlay

```
$ mkdir -p {upper,merged,work}
$ modprobe overlay
$ mount -t overlay overlay -olowerdir=/,upperdir=upper,workdir=work merged
```

mount some system folder on merged overlay file system

```
$ mount -o bind /dev merged/dev
$ mount -t proc proc merged/proc
$ mount -t sysfs sys merged/sys
$ mount -o bind /dev/pts merged/dev/pts
$ mount -o bind /dev/shm merged/dev/shm
$ mount -o bind /run merged/run      # for resolve.conf
$ sed -i -e '$a#chroot PS1\nPS1='"'"'\\u@test:\\w\\\$ '"'" \
  -e '/#chroot PS1/,+2d' merged/root/.bashrc
```

chroot to merged overlay

```
$ chroot merged
```

leave chroot

```
$ exit
```

umount file system

```
$ umount merged/dev/shm
$ umount merged/dev/pts
$ umount merged/dev
$ umount merged/proc
$ umount merged/sys
$ umount merged/run
$ umount merged
```

### sample scripts 

start.sh

```
#!/bin/bash
name=test
mkdir -p {upper,merged,work}
modprobe overlay
mount -t overlay overlay -olowerdir=/,upperdir=upper,workdir=work merged

mount -o bind /dev merged/dev
mount -t proc proc merged/proc
mount -t sysfs sys merged/sys
mount -o bind /dev/pts merged/dev/pts
mount -o bind /dev/shm merged/dev/shm
mount -o bind /run merged/run      # for resolve.conf
sed -i -e '$a#chroot PS1\nPS1='"'"'\\u@'$name':\\w\\\$ '"'" \
  -e '/#chroot PS1/,+2d' merged/root/.bashrc

mount -o bind /work merged/work
mount -o bind /advwork merged/advwork

chroot merged
```

stop.sh

```
#!/bin/bash

umount merged/work
umount merged/advwork

umount merged/dev/pts
umount merged/dev/shm
umount merged/dev
umount merged/proc
umount merged/sys
umount merged/run

umount merged
```

