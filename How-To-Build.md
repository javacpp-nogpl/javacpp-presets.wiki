Build for linux-x86_64 target.

# Note

The no-GPL pull request is already merged at upstream https://github.com/bytedeco/javacpp-presets/.

Pull request is https://github.com/bytedeco/javacpp-presets/pull/950.

So you don't need to use this repository anymore.

# Pre-requisite

## Tools

* Linux (CentOS 7 recommended)
* OpenJDK 8 
* maven 3
* cmake 3

For CentOS 7:

```
$ sudo yum install java-1.8.0-openjdk-devel cmake3
```

See [Installing Apache Maven](https://maven.apache.org/install.html) to install Maven 3.
Note: maven provided by CentOS 7 is too old so you can't use it.


## Development libraries

```shell
$ sudo yum install boost-devel ccache clang gcc-c++ gcc-gfortran java-1.8.0-openjdk-devel ant python python36-devel python36-pip swig file which wget unzip tar bzip2 gzip xz patch make autoconf-archive libtool bison flex perl nasm yasm alsa-lib-devel freeglut-devel gtk2-devel libusb-devel libusb1-devel curl-devel expat-devel gettext-devel openssl-devel zlib-devel SDL-devel libva-devel libxkbcommon-devel libxkbcommon-x11-devel xcb-util* fontconfig-devel libffi-devel ragel
```

You should remove libva and libva-devel.

```
$ sudo rpm -e libva libva-devel
```

# Build

Clone this repository and checkout ffmpeg-nogpl-extension branch.

Use maven to build:

```
$ mvn -pl ffmpeg install
```

If you want to build GPL version, add "-P ffmpeg-gpl" option.

## Tips

* To skip native rebuild, add `-Djavacpp.cppbuild.skip=true` argument to mvn.

# Use the generated artifact

You need to add two dependencies.

* org.bytedeco:ffmpeg:${version}
* org.bytedeco:ffmpeg:${version}:linux-x86_64

If you want to use GPL version, use "linux-x86_64-gpl" classifier instead.

