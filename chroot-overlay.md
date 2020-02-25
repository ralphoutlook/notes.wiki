
mount root filesystem to overlay

```
mkdir -p {upper,merged,work}
modprobe overlay
mount -t overlay overlay -olowerdir=/,upperdir=upper,workdir=work merged
```

mount some system folder on merged overlay file system

```
mount -o bind /dev merged/dev
mount -t proc proc merged/proc
mount -t sysfs sys merged/sys
mount -o bind /dev/pts merged/dev/pts
mount -o bind /dev/shm merged/dev/shm
mount -o bind /run merged/run
[ -d '/work' ] && mount -o bind /work merged/work
[ -d '/advwork' ] && mount -o bind /advwork merged/advwork
sed -i -e '$a#chroot PS1\nPS1='"'"'\\u@test:\\w\\\$ '"'" \
  -e '/#chroot PS1/,+2d' merged/root/.bashrc
```

