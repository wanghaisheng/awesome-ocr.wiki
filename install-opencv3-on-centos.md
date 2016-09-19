https://github.com/yingkai-liao/awsdf-game-testing/blob/91b0a0c330c91496064f032aaafcdc63734669de/README.md
```

Dependencies
=======================================

- Java JDK 7 or newer
- Apache Maven
- OpenCV 3.0.0 (compiled java libs can be found at project_root/opencv-3.0.0)

Build OpenCV Libraries (if want/need)
=======================================

To build OpenCV3.0.0 on CentOS7:

Install Dependencies:
```
yum groupinstall "Development Tools"
yum install epel-release
yum install cmake
yum install java-1.7.0-openjdk-devel.x86_64 
yum install maven
yum install ant
```
Build OpenCV:  
```
wget https://github.com/Itseez/opencv/archive/3.0.0.zip
unzip 3.0.0.zip
cd opencv-3.0.0
mkdir build
cd build
cmake -DBUILD_SHARED_LIBS=OFF  -DENABLE_PRECOMPILED_HEADERS=OFF ..
```
After cmake done, check tow points:
1. java in OpenCV modules to be build list.
2. PNG librariy is build from OpenCV's srouce code.
![check_cmake](https://raw.github.com/yingkai-liao/awsdf-game-testing/master/demo/opencv_install.png)

then run make command
```
make -j8
```
after done, copy libraries from /lib and /bin.

```


```


    install all the required packages using yum

    yum groupinstall "Development Tools" 
    yum install gcc 
    yum install cmake 
    yum install git
    yum install gtk2-devel
    yum install pkgconfig 
    yum install numpy 
    yum install ffmpeg

    Create working directory and check out the source code

    mkdir /opt/working
    cd /opt/working
    git clone https://github.com/Itseez/opencv.git
    cd opencv
    git checkout tags/2.4.8.2

    Create the Makefile

    mkdir release
    cd release
    cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local ..

    If using cmake version 2.6-patch 4 (check with cmake --version), then you'll need to comment out a line in the build. Comment out string(MD5 hash "${lines}") on line 50 in /opt/working/opencv/cmake/cl2cpp.cmake. Other options (including updating cmake) can be found at here.

    Build and install

    cd /opt/working/opencv/release
    make
    make install


```