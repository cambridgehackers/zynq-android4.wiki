# Fetch the sources

    repo init -u git://github.com/cambridgehackers/zedboard_manifests.git -b jb
    repo sync

# Configure the build

    source ./build/envsetup.sh
    lunch zedboard-userdebug

# Build Android and install to the SD card in /media/sdcard

    make -j32
    # make zImage, devicetree*.dtb, and ramdisk8M.image.gz
    make -j32 out/target/product/zedboard/zImage

    cp out/target/product/zedboard/system.img /media/sdcard
    cp out/target/product/zedboard/userdata.img /media/sdcard
    cp out/target/product/zedboard/zImage /media/sdcard
    cp out/target/product/zedboard/ramdisk8M.image.gz /media/sdcard
    cp out/target/product/zedboard/devicetree*.dtb /media/sdcard

# Install the bitstream

   cp ~/ZedBoard_OOB_Design/sd_image/BOOT.BIN /media/sdcard

# Ready to boot






    