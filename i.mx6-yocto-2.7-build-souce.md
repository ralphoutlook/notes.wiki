### core-minimal-image
```
$ bitbake core-image-minimal
```
### bootloader
build u-boot
```
$ bitbake u-boot-imx
```
build u-boot with more debug info
```
$ bitbake u-boot-imx -vDDD 
```
dump environment variables only
```
$ bitbake -e u-boot-imx
```
### kernel
build kernel
```
$ bitbake linux-imx
```
### built files
```
$ ls tmp/work ....
```

