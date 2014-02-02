# Tools
   * http://source.android.com/source/using-repo.html


# Fetch the sources

    ## choose xylon.xml instead of default.xml for the xylon ZGPU-ZED_120919 reference design
    repo init -u git://github.com/cambridgehackers/zynq-android4.git -b jb -m default.xml
    repo sync

# Configure the build

    source ./build/envsetup.sh
    lunch zedboard-userdebug

# Build Android and install to the SD card in /media/sdcard

    make -j4

    cp out/target/product/zedboard/system.img /media/sdcard
    cp out/target/product/zedboard/userdata.img /media/sdcard







    