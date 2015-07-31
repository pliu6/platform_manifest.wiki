**Build android 4.4.4 image for Nexus 5**

    repo init -u git://github.com/pliu6/platform_manifest.git -b android-4.4.4_r1
    repo sync
    . build/envsetup.sh
    lunch aosp_hammerhead-userdebug
    make clean
    make updatepackage

If everything goes properly, we will get the image in out/target/product/hammerhead with name aosp_hammerhead-img*.zip