# How to build for Linux x86_64

## Pre-requisite

### Tools

* Linux (CentOS 7 recommended)
* OpenJDK 8 or later
* maven 3
* cmake 3

For CentOS 7:

    $ sudo yum install java-1.8.0-openjdk-devel maven cmake3

### Development libraries

    $ sudo yum install boost-devel ccache clang gcc-c++ gcc-gfortran java-1.8.0-openjdk-devel \
        ant python python36-devel python36-pip swig file which wget unzip tar bzip2 gzip xz patch \
        make autoconf-archive libtool bison flex perl nasm yasm alsa-lib-devel freeglut-devel \
        gtk2-devel libusb-devel libusb1-devel curl-devel expat-devel gettext-devel openssl-devel zlib-devel \
        SDL-devel libva-devel libxkbcommon-devel libxkbcommon-x11-devel xcb-util* fontconfig-devel libffi-devel ragel


## Build

Clone this repository, and checkout one of ffmpeg-nogpl* branch.

Use maven to build:

    $ mvn --projects ffmpeg-nogpl install