## references
- [L4.19.35_1.1.0_LINUX_DOCS](https://www.nxp.com/webapp/Download?colCode=L4.19.35_1.1.0_LINUX_DOCS)
  - i.MX_Linux_Release_Notes.pdf
    - kernel 4.19.35
    - u-boot v2019.04
    - Yocto project v2.7 Warrior 
***
## Yocto Project Setup 
fetch manifest
```
$ repo init -u https://source.codeaurora.org/external/imx/imx-manifest  -b imx-linux-warrior -m imx-4.19.35-1.1.0.xml
```
sync source
```
$ repo sync
```
set up environment first time
```
MACHINE=imx6dlsabresd EULA=1 source fsl-setup-release.sh -b build.imx6dlsabresd -e x11
```
for machine information, you have to check '`i.MX_Linux_Release_Notes.pdf`'. 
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