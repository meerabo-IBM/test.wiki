# Building OpenJDK 8

OpenJDK version 1.8 has been successfully built and tested for Linux on z Systems. The following instructions can be used for SLES 12.

_**General Notes:**_  
i) _When following the steps below please use a standard permission user unless otherwise specified._

ii) _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

### Step 1: Install the build dependencies:
```
sudo zypper install -y git-core mercurial zip bzip2 unzip tar ccache make gcc gcc-c++ ca-certificates-cacert ca-certificates-mozilla libstdc++-devel alsa-devel cups-devel xorg-x11-devel libjpeg62-devel giflib-devel curl rpm-build gpg java-1_7_0-openjdk-devel libffi48-devel
```
### Step 2: Prepare Environment:
 ```
    mkdir /<source_root>/openjdkathome
    cd /<source_root>/openjdkathome
    git clone https://github.com/hgomez/obuildfactory.git
```
* Add the cpu architecture with debug option for z, so it will build on z. Edit the file `/<source_root>/openjdkathome/obuildfactory/openjdk8/linux/build.sh`, and add elif block after 218 line with the following in function build_new():
```
        elif [ "$CPU_BUILD_ARCH" = "s390x" ]; then
            BUILD_PROFILE=linux-s390x-normal-server-release
            EXTRA_FLAGS=$XEXTRA_FLAGS "--with-jvm-variants=zero --with-jvm-interpreter=cpp"
```
* Add elif block after 240 line with the following in function build_new():
```
        elif [ "$CPU_BUILD_ARCH" = "s390x" ]; then
            BUILD_PROFILE=linux-s390x-normal-server-release
            EXTRA_FLAGS="--with-jvm-variants=zero --with-jvm-interpreter=cpp"
```
### Step 3: Building OpenJDK
```
cd /<source_root>/openjdkathome
sudo XUSE_NEW_BUILD_SYSTEM=true XBUILD=true ./obuildfactory/openjdk8/linux/standalone-job.sh  
```
### Step 4: Export required java environment variables
```
 export JAVA_HOME=/<source_root>/openjdkathome/sources/openjdk8/build/linux-s390x-normal-server-release/jdk
 export PATH=/<source_root>/openjdkathome/sources/openjdk8/build/linux-s390x-normal-server-release/jdk/bin/:$PATH
```
#### References:
https://github.com/hgomez/obuildfactory/wiki/How-to-build-and-package-OpenJDK-8-on-Linux