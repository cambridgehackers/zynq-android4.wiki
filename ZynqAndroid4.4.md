# Tools
   * http://source.android.com/source/using-repo.html

# Fetch repo
    curl http://commondatastorage.googleapis.com/git-repo-downloads/repo > ~/bin/repo    
    chmod a+x ~/bin/repo  
    export PATH=~/bin:$PATH

# Fetch the sources
    repo init -u git://github.com/cambridgehackers/zynq-android4.git -b android-4.4 -m default.xml
    repo sync

# Configure the build

    source ./build/envsetup.sh
    lunch zedboard-userdebug

# Build Android

    make -j4

    cp out/target/product/zedboard/system.img /media/sdcard
    cp out/target/product/zedboard/userdata.img /media/sdcard







    