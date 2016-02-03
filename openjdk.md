### Steps to build OpenJDK 1.8.0 on SLES12

### Step 1: Install the dependencies:

```
zypper install -y git-core mercurial zip bzip2 unzip tar ccache make gcc gcc-c++ ca-certificates-cacert ca-certificates-mozilla libstdc++-devel alsa-devel cups-devel xorg-x11-devel libjpeg62-devel giflib-devel curl rpm-build gpg java-1_7_0-openjdk-devel libffi48-devel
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
XUSE_NEW_BUILD_SYSTEM=true XBUILD=true ./obuildfactory/openjdk8/linux/standalone-job.sh  
```