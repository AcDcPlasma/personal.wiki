Breapad for arm example

Set NDK_HOME environment variable

cmake ../src -G "Ninja" -DCMAKE_TOOLCHAIN_FILE=%NDK_HOME%/build/cmake/android.toolchain.cmake -DCMAKE_SYSTEM_NAME=Android -DCMAKE_BUILD_TYPE=Debug -DANDROID_TOOLCHAIN_NAME=arm-linux-androideabi-4.9 -DANDROID_TOOLCHAIN=clang -DCMAKE_ANDROID_ARCH=arm -DANDROID_STL=c++_static -DCMAKE_ANDROID_STL_TYPE=c++_static -DANDROID_ABI=armeabi-v7a -DANDROID_ARM_MODE=arm 
