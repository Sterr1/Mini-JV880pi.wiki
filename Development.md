This page contains information relevant for developers.


## Developing in the cloud

This is the quickest way to start coding without having to set up software locally. Click on

![image](https://user-images.githubusercontent.com/2480569/168447688-62ccdac3-6375-4c29-baf4-44758dd46636.png)

Paste (__Command-SHIFT-V__) the following:

```
git checkout i2c # if you want to edit a particular branch
git submodule update --init --recursive
sh -ex submod.sh # Get particular git commits of the submodules
wget -q https://developer.arm.com/-/media/Files/downloads/gnu-a/10.3-2021.07/binrel/gcc-arm-10.3-2021.07-x86_64-aarch64-none-elf.tar.xz
tar xf *-aarch64-none-elf.tar.xz
# wget -q https://developer.arm.com/-/media/Files/downloads/gnu-a/10.3-2021.07/binrel/gcc-arm-10.3-2021.07-x86_64-arm-none-eabi.tar.xz
# tar xf *-arm-none-eabi.tar.xz
export PATH=$(readlink -f ./gcc-*aarch64-none*/bin/):$PATH
RPI=3 bash -ex build.sh

# To rebuild
RPI=3 bash -ex re.sh

# To build all version cores
bash -ex build_all.sh
# All cores compiled and placed to build folder
```