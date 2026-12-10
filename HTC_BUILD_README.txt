defconfig file: hiau_ml_tuhl_defconfig (arm-eabi-4.9)

Download:
=========
If you are not already using an AOSP toolchain (included in an AOSP build tree), download the corresponding official android toolchain for the arm-eabi specified above for this device:
        
git clone https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9 for 4.9
(use darwin-x86 in place of linux-x86 for mac)


Build the kernel:
=================
set the following environment variables:

export TOP=$(pwd) [The current folder path with kernel-3.0 subfolder]
export TOOLCHAIN=<aarch64-linux-android-4.9 toolchain path>/bin/aarch64-linux-android- [The toolchain path]
mkdir -p $TOP/KERNEL_OBJ [KERNEL_OBJ will be the output path]

build the kernel:
1. make -C kernel-3.10 O=$TOP/KERNEL_OBJ ARCH=arm64 MTK_TARGET_PROJECT=htc_a55ml_dtul CROSS_COMPILE=$TOOLCHAIN ROOTDIR=$TOP a55ml_dtul-om_defconfig
2. make -C kernel-3.10 O=$TOP/KERNEL_OBJ ARCH=arm64 MTK_TARGET_PROJECT=htc_a55ml_dtul CROSS_COMPILE=$TOOLCHAIN ROOTDIR=$TOP oldconfig
3. make -C kernel-3.10 O=$TOP/KERNEL_OBJ ARCH=arm64 MTK_TARGET_PROJECT=htc_a55ml_dtul CROSS_COMPILE=$TOOLCHAIN ROOTDIR=$TOP headers_install
4. make -C kernel-3.10 O=$TOP/KERNEL_OBJ ARCH=arm64 MTK_TARGET_PROJECT=htc_a55ml_dtul CROSS_COMPILE=$TOOLCHAIN ROOTDIR=$TOP ROOTDIR=$TOP -j4 


Output Binary Files:
====================
After the build process is finished, there should be a file named "Image.gz-dtb" found in $TOP/KERNEL_OBJ/arch/arm64/boot/ 
If you are building a rom with this kernel Image.gz-dtb, copy it into your build's output folder and rename it to "kernel".
You will also need the following kernel modules. These will eventually be installed into /system/lib/modules on the device.

kernel modules:
./driver/*.ko

If you have already built and installed a boot.img with root access you can also install the modules directly into the device using "adb remount" and "apb push [file] system/lib/modules/" for each file listed above. After installing files set permissions with "adb shell chmod 0644 system/lib/modules/*" and "adb reboot"
For additional information:

=========================== 
http://htcdev.com
