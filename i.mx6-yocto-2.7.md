# i.mx6 yocto 2.7 Notes
## references
- [L4.19.35_1.1.0_LINUX_DOCS](https://www.nxp.com/webapp/Download?colCode=L4.19.35_1.1.0_LINUX_DOCS)
  - i.MX_Linux_Release_Notes.pdf
    - kernel 4.19.35
    - u-boot v2019.04
    - Yocto project v2.7 Warrior 
***
## Yocto Project Setup 
### source
fetch manifest
```
$ repo init -u https://source.codeaurora.org/external/imx/imx-manifest \
  -b imx-linux-warrior -m imx-4.19.35-1.1.0.xml
```
sync source
```
$ repo sync
```
### environment
set up environment first time
```
$ MACHINE=imx6dlsabresd EULA=1 source fsl-setup-release.sh -b build.imx6dlsabresd -e x11
```
then, you can run the command after 1st time. 
```
$ source setup-environment build.imx6dlsabresd
```
### machine list and features
for machine information, you have to check "`i.MX_Linux_Release_Notes.pdf`". 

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
### devtool
modify code
```
$ devtool modify u-boot-imx
```
workflow
- devtool modify u-boot-imx
- source code will be located in `workspace/sources/u-boot-imx`
- edit source
- compile source with `devtool build u-boot-imx`
- create patch and update recipe with `devtool update-recipe u-boot-imx`
***
## source code link info
**imx manifest repository**
```
https://source.codeaurora.org/external/imx/imx-manifest
```
**manifest file**
```
imx-4.19.35-1.1.0.xml
```