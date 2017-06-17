# Android
### Required Software
* Android-NDK (r14 or newer): `https://developer.android.com/ndk/downloads/index.html`
* Java
* Probably more

### Building
> At the moment of writing, you will need to `git checkout android-fixes-2` before building

Go to the `REGoth-Android`-Subfolder, run the following command to build the APK and install it on the connected device:
```sh
ANDROID_NDK_HOME=path/to/android-ndk ./gradlew installArmDebug
```

# Fedora
### Required packages
```gcc  
gcc-c++  
cmake  
cmake-data  
libsndfile-devel  
openal-soft-devel  
flac-devel  
libvorbis-devel  
libjpeg-turbo-devel  
freetype-devel  
glew-devel  
libXrandr-devel  
libXinerama-devel  
libxcb-devel  
xcb-util-devel (provide randr extension)  
xcb-util-image-devel  
libXcursor-devel  
systemd-devel (provide udev-devel)
vulkan-devel (now that the project use vulkan)  
alsa-lib-devel (fedora 26 required)
```

### Build command
```sh```
dnf install allThePackageAbove  
cd path/To/Project  
mkdir build  
cd build  
cmake -DCMAKE_BUILD_TYPE=Release ..  
make -j4  
```

# Debian Stretch
### Required packages
```gcc  
gcc-c++
cmake
libxinerama-dev
libvulkan-dev
libxcursor-dev
libx11-xcb-dev
libxcb-image0-dev
libxcb-randr0-dev
libudev-dev
libopenal-dev
freeglut3-dev
libjpeg-dev
libfreetype6-dev
libxrandr-dev
libglew-dev
libsndfile1-dev
libasound2-dev 
alsa-utils
alsa-oss
```

### Build command
```sh```
apt-get install allThePackageAbove  
cd path/To/Project
mkdir build
cd build 
cmake -DCMAKE_BUILD_TYPE=Release ..  
make -j4  
```

# Ubuntu
TODO