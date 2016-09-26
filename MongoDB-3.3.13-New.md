[MongoDB](http://mongodb.org/) 3.3.12 has been ported to Linux on IBM z Systems. The following build instructions have been tested on RHEL 7.1 and SLES 12.

_**General Notes:**_  
i) _When following the steps below please use a standard permission user unless otherwise specified._

ii) _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Building MongoDB

1. Building MongoDB requires a lot of disk space. Before attempting the build, ensure that you have 30GB of free space. You will also need root access to perform some of the steps below, e.g. installing libraries into system locations.

2. Install the dependencies


    **RHEL7:**

        sudo yum install wget tar make flex gcc gcc-c++ binutils-devel bzip2 glibc-devel.s390 git subversion glibc-devel.s390x binutils-devel.s390x unzip zip texinfo openssl-devel.s390

    **SLES12:**
        
        sudo zypper install wget tar make flex gcc gcc-c++ binutils-devel bzip2 git subversion binutils-devel.s390x unzip zip texinfo glibc-devel glibc-devel-32bit python-xml python-devel

    **Install GCC 5.3 on RHEL7/SLES12: (MongoDB 3.3.12 requires GCC 5.3:)**

        git clone https://github.com/gcc-mirror/gcc
        cd gcc
        git checkout gcc-5_3_0-release
        ./contrib/download_prerequisites
        ./configure --prefix="/opt/gcc"  --enable-shared --with-system-zlib --enable-threads=posix --enable-__cxa_atexit --enable-checking --enable-gnu-indirect-function --enable-languages="c,c++" --disable-bootstrap
        make
        sudo make install
        sudo ln -sf /opt/gcc/bin/gcc /usr/bin/gcc
        sudo ln -sf /opt/gcc/bin/g++ /usr/bin/g++


3. Building MongoDB requires SCons-2.3.5.1. Download scons-2.3.5-1.noarch.rpm from [SCons project page](http://superb-sea2.dl.sourceforge.net/project/scons/scons/2.3.5/scons-2.3.5-1.noarch.rpm) and install it like this:

        sudo rpm -i scons-2.3.5-1.noarch.rpm
  
4. Clone the latest MongoDB 3.3.12 branch from our GitHub repo, which includes the changes for big-endian platforms.

        git clone https://github.com/mongodb/mongo
        cd mongo
        git checkout r3.3.12

5. In the mongo/ directory, execute the following command to build MongoDB:

        scons --opt --allocator=system all --use-s390x-crc32=off

## Building MongoDB tools

1. Since version 3.0, tools such as mongodump, mongoexport, mongoimport and mongorestore have been rewritten in Go and moved to a different GitHub repository. Clone the source code and check out release master-branch:

        git clone https://github.com/mongodb/mongo-tools
        cd mongo-tools
        git checkout r3.3.11

2. Install gccgo according to the instructions in [Building gccgo] (https://github.com/linux-on-ibm-z/docs/wiki/Building-gccgo?cm_mc_uid=60971096199214062909410&cm_mc_sid_50200000=1438603503).

3. Make sure the gccgo executables are in your search path:

        export PATH=/opt/gccgo/bin:$PATH
        export LD_LIBRARY_PATH=/opt/gccgo/lib64:$LD_LIBRARY_PATH

   (This will change your default GCC version to 6.0. If you need to build MongoDB again, the PATH variable needs to be changed back to pick up GCC 5.3 to before re-building MongoDB.)

4. Run the script to build MongoDB tools:

        cd mongo-tools
        ./build.sh

## Testing (Optional)

1. To run self-verifying tests, two Python modules [PyMongo](http://api.mongodb.org/python/current/) and [PyYAML](http://pyyaml.org/wiki/PyYAML) must be installed.

   To check if you have those two modules installed, run:

        python -c "import pymongo; import yaml"

   If both modules are installed already, nothing will be printed to the console. Otherwise, the console will print an error message, such as "No module named yaml" or "No module named pymongo".

   To install PyMongo on RHEL 7.1 or SLES 12, build the driver from source:

        git clone git://github.com/mongodb/mongo-python-driver.git pymongo
        cd pymongo
        python setup.py install

   PyYAML should be included in RHEL 7 by default. In case you do not have PyYAML installed, install it with YUM:

        sudo yum install PyYAML

   To install PyYAML on SLES 12, build it from source:

        git clone https://github.com/yaml/pyyaml.git
        cd pyyaml
        python setup.py install

2. There are 3 main categories of tests:

   * JavaScript integration tests
   * "New-style" C++ unit tests
   * "Old-style" (deprecating) C++ dbtests

   To run JavaScript integeration tests:

        cd mongo
        python buildscripts/resmoke.py --suites=core

   To run C++ unit tests:

        cd mongo
        python buildscripts/resmoke.py --suites=unittests

   To run C++ dbtests:

        cd mongo
        ./dbtest

   More details about testing can be found at [MongoDB Manual](https://docs.mongodb.org/manual/contributors/tutorial/test-the-mongodb-server/).

## Installation

The binaries will be output in the mongo/ and mongo-tools/bin/ directories. To install them properly, execute these commands:

    for i in mongo mongobridge mongod mongoperf mongos ; do
        cp mongo/$i /usr/local/bin/
        chmod 755 /usr/local/bin/$i
    done

    for i in mongodump mongoexport mongofiles mongoimport \
            mongooplog mongorestore mongostat mongotop ; do
        cp mongo-tools/bin/$i /usr/local/bin/
        chmod 755 /usr/local/bin/$i
    done

## References

- [MongoDB manual](https://github.com/mongodb/mongo/wiki/Build-Mongodb-From-Source)
- [More information on running MongoDB for the first time](http://docs.mongodb.org/manual/tutorial/install-mongodb-on-linux/#run-mongodb)
