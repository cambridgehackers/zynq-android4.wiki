# Initialize repo to the jellybean branch

`repo init -u git://github.com/cambridgehackers/zedboard_manifests.git -b jb`

# fetch the sources
`repo sync`

# Configure the build

`source ./build/envsetup.sh`

`lunch zedboard-userdebug`

# Build
`make -j32`

