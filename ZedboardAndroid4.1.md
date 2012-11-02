# Fetch the sources

    repo init -u git://github.com/cambridgehackers/zedboard_manifests.git -b jb
    repo sync

# Configure the build

    source ./build/envsetup.sh
    lunch zedboard-userdebug

# Build Android

    make -j32

# Build the kernel

    pushd device/xilinx/kernel
    ## follow the instructions at https://github.com/cambridgehackers/device_xilinx_kernel/wiki/ZedboardKernel
    
## install the kernel to /media/sdcard
    cp arch/arm/boot/zImage /media/sdcard
    cp arch/arm/boot/devicetree*.dtb /media/sdcard

# Install Android to SD card in /media/sdcard

    cp out/target/product/zedboard/system.img /media/sdcard
    cp out/target/product/zedboard/userdata.img /media/sdcard
    # pad ramdisk.img with zeros to make it 256K bytes
    cat out/target/product/zedboard/ramdisk.img /dev/zero | dd of=/media/sdcard/ramdisk8M.image.gz bs=1k count=256

# Install the bitstream

   cp ~/ZedBoard_OOB_Design/sd_image/BOOT.BIN /media/sdcard

# Ready to boot






    