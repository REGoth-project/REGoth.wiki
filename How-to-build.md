# How to build the project

## Fedora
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
```

### Build command
```sh
dnf install allThePackageAbove  
cd path/To/Project  
mkdir build  
cd build  
cmake -DCMAKE_BUILD_TYPE=Release ..  
make -j4  
```

## Ubuntu
TODO