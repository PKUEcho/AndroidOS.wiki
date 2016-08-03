_This is course material for Android OS class in Peking University._


**Target: x86 64 bits AOSP and 3.10 Custom Kernel for Android emulator**

**Host: Ubuntu 14.04**


References Materials:

1. Official site: https://source.android.com/source/

1. Tutorial 1: https://github.com/openthos/openthos/wiki/AOSP-6.0-x86_64-kernel-3.10-in-ubuntu-15.04

1. Tutorial 2: https://github.com/catalinionita/Ecryptfs-Tools-for-Android/wiki/Building-and-running-x86_64-Android-Emulator-with-ecryptfs-support

1. AOSP mirror for developers in Chinese: https://lug.ustc.edu.cn/wiki/mirrors/help/aosp

### Step 1. Download AOSP source.

First, we download repo, which helps us download and manage the AOSP codes.

    $ mkdir ~/bin

    $ PATH=~/bin:$PATH

    $ curl https://storage-googleapis.lug.ustc.edu.cn/git-repo-downloads/repo > ~/bin/repo

    $ chmod a+x ~/bin/repo

We then create a working directory.

    $ mkdir AOSP_6.0.1
    $ cd AOSP_6.0.1

Init the repo by specifying the Android version we want to build. We use ustc mirror instead of official google repository.

    $ repo init -u git://mirrors.ustc.edu.cn/aosp/platform/manifest -b android-6.0.1_r46

Download all source code (More 30G, so it may take hours)

    $ repo sync

### Step 2. Compile AOSP for x86_64 emulator

Initialize the build environment. This should be done every time you want to build in a new shell.

    $ source build/envsetup.sh

    $ lunch aosp_x86_64-eng

Install necessary packages for Ubuntu.

    $ sudo apt-get install -y git-core gnupg flex bison gperf build-essential zip curl libc6-dev libncurses5-dev x11proto-core-dev libx11-dev libreadline6-dev libgl1-mesa-dev g++-multilib mingw32 schedtool tofrodos python-markdown pngquant libxml2-utils xsltproc zlib1g-dev libxext-dev openjdk-7-jdk gettext bc mtools lib32z1 lib32ncurses5 lib32bz2-1.0 python-pip libyaml-dev python-dev squashfs-tools

    $ sudo pip install prettytable Mako pyaml dateutils --upgrade

Finally compile it. It may still fail due to some missing packages. Just google and apt-get them. If you can't see the error message clearly due to the output from multi-threads, try type make only without -j8.

    $ make -j8


### Step 3. Run emulator

    $ emulator -verbose -show-kernel

if the emulator is stuck as a black screen and the shell outputs “ping command... /ddms”, follow this [link](https://code.google.com/p/android/issues/detail?id=174557#c10) by two steps: download the modified [bios.bin](https://android.googlecode.com/issues/attachment?aid=1745570010000&name=bios.bin&token=ABZ6GAcFOKIL2bD_RNiBCQVZEV0SO_hLlA%3A1470218839181&id=174557&mod_ts_token=ABZ6GAeZS-_PZ8T06_uxgemze9JXJ4i6_w%3A1470218839181), and then replace the original one with this new one:

    $ mv bios.bin ./prebuilts/qemu-kernel/x86/pc-bios/

Then run emulator again.


***

Now we're done with AOSP now. However, Google manages Linux Kernel source separately from AOSP. In current AOSP tree, we only have a binary Kernel image. So next we will download and compile the Kernel code.

### Step 4. Download Linux Kernel Code.

We put kernel code outside of the AOSP directory.

    $ cd ..

Download the code from mirror (around 1G)

    $ git clone git://mirrors.ustc.edu.cn/aosp/kernel/goldfish.git

Checkout the workable version (we notice that branch android-goldfish-3.10 doesn't work yet).

    $ cd goldfish

    $ git checkout android-goldfish-3.10-m-dev


### Step 5. Compile the Kernel Code.

Setup the environments first.

    $ export ARCH=x86_64

    $ export CROSS_COMPILE=../AOSP_6.0.1/prebuilts/gcc/linux-x86/x86/x86_64-linux-android-4.9/bin/x86_64-linux-android-

Make configure file.

    $ make ARCH=x86_64 x86_64_emu_defconfig

Before we finally make it, we need to disable SELinux, otherwise it can not boot on my environment (don't why). There're many ways to accomplish that, one of which is just commenting out one line: CONFIG_SECURITY_SELINUX=y from .config file.

Finally we build then Kernel. Again it may take some time.

    $ make CC="${CROSS_COMPILE}gcc -mno-android" bzImage -j8


***

Now, we get everything ready. We can run the emulator with our custom Kernel image now.

    $ cd ../AOSP_6.0.1/

    $ emulator -kernel ../goldfish/arch/x86_64/boot/bzImage -show-kernel

If everything goes right, your emulator should boot successfully. Go to Setting->About Phone to check the AOSP version and Kernel version.