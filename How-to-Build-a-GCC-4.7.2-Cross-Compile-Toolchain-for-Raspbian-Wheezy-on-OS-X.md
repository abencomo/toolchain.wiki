The [Raspberry Pi GitHub](https://github.com/raspberrypi/tools) project already provides cross‐compilation toolchains, but they are only for Linux. If you use a Mac OS X system for development, then you have to build your own C cross compiler.

This page describes how you can establish a fully featured cross‐compilation environment for building code for the [Raspberry Pi 2 Model B](https://www.raspberrypi.org/products/raspberry-pi-2-model-b/) (ARM Cortex-A7) platform using your OS X desktop or laptop.

>While all of the steps in this article work at the time it was created, it is entirely possible that some steps will change as updates are performed on the OS X releases and the toolchain. Therefore, check this page for updates. The primary aim of this article is to ensure that you grasp the concepts behind cross‐compilation.

## Install Homebrew
You will need Hombrew to install some dependencies. If you haven’t already installed it, then you can run the command below:

ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

>I've had problems with the above command in the past so if that is also your case, then you can try this one instead:

>curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install | ruby

## Install packages
* `brew tap homebrew/versions`
* `brew install gcc47`
* `brew install autoconf`
* `brew install crosstool-ng`
* `brew tap homebrew/dupes`
* `brew install grep --with-default-name`
* `brew install gettext`
* `brew link --force gettext`
* `brew install ncurses`
* `brew link --force ncurses`

You will also need XCode command line tools:
* `xcode-select --install`

## Update ~/.bash_profile
* `nano ~/.bash_profile`
* `export PATH=/usr/local/bin/:$PATH`

Press `control` + `x` to save the file and then source it:
* `source ~/.bash_profile`

Create a link to it:
* `cd /usr/local/bin/`
* `ln -s gcc-4.7 gcc`

Verify that 4.7 is now the shell default version:
* `gcc --version`

## Make crosstool-ng use GNU grep 
Edit paths.sh and change the grep line to:
* `chmod u+w /usr/local/Cellar/crosstool-ng/1.21.0/lib/ct-ng.1.21.0/paths.sh`
* `nano paths.sh`
* `export grep="/usr/local/bin/grep"`

## Create two case-sensitive disk images
From Terminal, run this command:

* `mkdir xtools-images`

Then, open up Disk Utility and click on the New Image button.

![1-1](https://github.com/abencomo/images/blob/master/dmg-images.png)

Add a disk at least 6GB in size. This will house all the source code and object files when all said and done.

![1-2](https://github.com/abencomo/images/blob/master/xtools-build-env.png)

The next disk can be exactly the same but only 500MB in size. (When fully compiled and compressed everything turned out to be around 107MB)

![1-3](https://github.com/abencomo/images/blob/master/rpi-xtools.png)

>If don't want to use Disk Utility, then you can run these 2 commands from the terminal:

>**hdiutil create -size 6g -attach -type SPARSE -fs 'Case-sensitive Journaled HFS+' -volname xtools-build-env xtools-build-env**

>**hdiutil create -size 500m -attach -type SPARSE -fs 'Case-sensitive Journaled HFS+' -volname rpi-xtools rpi-xtools**

## Set up crosstools-ng
From Terminal, run these commands:
* `chmod 777 /Volumes/rpi-xtools/`
* `chmod 777 /Volumes/rpi-xtools/.Trashes/`
* `cd /Volumes/xtools-build-env/`
* `mkdir src`

Download this [.config](https://github.com/abencomo/toolchain/blob/master/ARMv7-a/config/.config) file and copy it into the /Volumes/xtools-build-env/ directory as .config (make sure it has the front .dot after it was downloaded).

> The Raspberry Pi 2 has a Cortex-A7 processor with NEON optimization and supports floating-point hardware.  Therefore, the .config file is setup for -mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard

>Notice that using hard floats means that when you are working with floating‐point numbers on the RPi you are using the on‐chip floating‐point unit (FPU); which and the operations are much faster than soft float operations.

Now, launch the crosstool configuration application:
* `ct-ng menuconfig`

**Make sure that under "Paths and misc options", the "Stop after extracting tarballs" option is SELECTED, as shown below:**

![1-4](https://github.com/abencomo/images/blob/master/extract-traballs.png)

## Build and extract the packages
The first build attend opens a lot of files in parallel so you have to set this in the Terminal:
* `ulimit -n 4096`
* `ct-ng build`

>The build command will stop after extracting all the sources.

## Apply patches to to glibc
Download this [Makefile](https://github.com/abencomo/toolchain/blob/master/ARMv7-a/patch/sunrpc/Makefile) file and copy it into the /Volumes/xtools-build-env/.build/src/glibc-2.21/sunrpc/ directory.
Then, download this [types.h](https://github.com/abencomo/toolchain/blob/master/ARMv7-a/patch/sunrpc/rpc/types.h) file and copy it into the /Volumes/xtools-build-env/.build/src/glibc-2.21/sunrpc/rpc/ directory.

## Reconfigure settings 
Launch **ct-ng menuconfig** again and unselect the "Stop after extracting tarballs" option  under "Paths and misc options". Open up:
* `ct-ng menuconfig`

![1-5](https://github.com/abencomo/images/blob/master/no-extract-traballs.png)

## Run the build again
* `ct-ng build`

This will take 20-30 minutes to build, so you can have a cup of coffee or tea!

## To launch the toolchain
Run this command from terminal:
* `hdiutil attach rpi-xtools.dmg`

## To test it 
Create a **_test.c_** file in your OS X system:
* `cat > test.c`

    >`#include <stdio.h>`

    >`int main() { printf("Hello, world!\n"); return 0; }`

(Hit ctrl-d to escape)
* `/Volumes/rpi-xtools/arm-unknown-linux-gnueabi-gcc -o test test.c`

Copy test over to your Raspberry Pi.
* `rsync -rtzh --delete test pi@raspberrypi:/home/pi`

Then ssh in and run the test executable
* `ssh pi@raspberrypi '/home/pi/test'`