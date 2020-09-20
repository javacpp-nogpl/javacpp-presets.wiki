# How to build for Linux x86_64

## Pre-requisite

* Linux (CentOS 7 recommended)
* OpenJDK 8 or later
* maven 3
* cmake 3

For CentOS 7:

    $ sudo yum install java-1.8.0-openjdk-devel maven cmake3

## Build

Clone this repository, and checkout one of ffmpeg-nogpl* branch.

Use maven to build:

    $ mvn --projects ffmpeg-nogpl install