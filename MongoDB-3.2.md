# Building MongoDB 3.2

MongoDB can be built for a Linux on z System running RHEL 7.1/6.6 and SLES 12/11 by following the instructions below. Note that V8z will also need to be built, as referenced below. These instructions have been used to successfully build version 3.2.0 of MongoDB.

**NOTE:** When following the steps below please use a standard permission user unless otherwise specified. It's suggested that you create a new working directory from which to execute the instructions below (unless otherwise specified).

1.	Install the build time dependencies 

		On RHEL systems:

		yum install -y gcc gcc-c++ git make python subversion git tar python-setuptools.noarch wget

		On SLES systems:

		zypper install -y gcc gcc-c++ git make python subversion git tar python-setuptools wget

2.	MongoDB includes V8 3.12 in its source tree, but that version does not support IBM z Systems, so it will need to be linked with a version of V8 that has been ported to z.Fetch the V8z code from the 3.14-s390 branch, build the 64-bit libv8.so, and install it into the normal system locations, usually under /usr/lib/ or /usr/lib64/.See this article for complete instructions: [Building V8 libraries](https://github.com/linux-on-ibm-z/docs/wiki/Building-V8-libraries).
	   

3.	Building MongoDB requires SCons. Download scons-2.3.1-1.noarch.rpm from SCons 2.3.1 Downloads and install it like this:

		wget -O scons-2.3.1-1.noarch.rpm  http://sourceforge.net/projects/scons/files/scons/2.3.1/scons-2.3.1-1.noarch.rpm/download 
		rpm -i scons-2.3.1-1.noarch.rpm

        
4.	Install pip-6.1.1		
		
		wget -O pip-6.1.1.tar.gz https://pypi.python.org/packages/source/p/pip/pip-6.1.1.tar.gz && tar -xvf pip-6.1.1.tar.gz && cd pip-6.1.1 && python setup.py install
		  
		  
5.	Clone the latest MongoDB port for Power, which includes the changes for big-endian platforms. Then change into the mongo directory.

        cd /<mongo_src_root>/
		git clone https://github.com/ibmsoe/mongo mongo
		cd mongo
		git fetch
		git checkout v3.2.0
		
6.	In order to use the V8 APIs in libv8.so, MongoDB requires the corresponding V8 headers.If you did not install the V8 header files in a system location (e.g. /usr/include/ or /usr/local/include/), copy them from the v8z/include directory into mongo/src/.
		
		cp <v8z-path>/include/*.h /<mongo_src_root>/mongo/src/



7.  In the mongo/ directory, execute the following to build:
	(64-bit)
		
		cd /<mongo_src_root>/mongo
		scons --64 --usev8 --use-system-v8 all

	You can replace "all" with specific targets you are interested in building, e.g. mongo, mongod, etc.
		
		

8.	The binaries will be output in the mongo directory. To install them properly, execute these commands:

		for i in bsondump mongo mongobridge mongod mongodump \
			mongoexport mongofiles mongoimport mongooplog \
			mongoperf mongorestore mongos mongostat mongotop ; do
			strip $i
			cp $i /usr/local/bin/
			chmod 755 /usr/local/bin/$i
		done
		
9.	General purpose smoke tests are available from MongoDB Tests and may be used to validate the MongoDB build as follows:

	  1.Clone a recent version of pymongo

			
		git clone git://github.com/mongodb/mongo-python-driver.git pymongo
		cd pymongo
		git checkout v2.6
			

	  2.Install pymongo by running the following command

		python setup.py install

	  3.To run all tests it's suggested that you create and run a shell script such as the following:

		echo '#!/bin/bash' > run_smoke_tests.sh
		echo 'mkdir -p smoke_logs' >> run_smoke_tests.sh
		echo 'find jstests/core -name "*.js" | sort | \' >> run_smoke_tests.sh
		echo 'while read -r line ; do' >> run_smoke_tests.sh
		echo '    dname=`dirname $line`' >> run_smoke_tests.sh
		echo '    fname=`basename $line`' >> run_smoke_tests.sh
		echo '    echo `date` "$line" >> smoke_logs/smoke_list.log' >> run_smoke_tests.sh
		echo '    rm -r /data/db/*' >> run_smoke_tests.sh
		echo '    mkdir -p smoke_logs/$dname' >> run_smoke_tests.sh
		echo '    python buildscripts/smoke.py --mode=files $dname/$fname &> smoke_logs/$dname/$fname.log' >> run_smoke_tests.sh
		echo 'done' >> run_smoke_tests.sh
		chmod +x run_smoke_tests.sh
		./run_smoke_tests.sh &

	The above script will write a log of each test into smoke_logs/jstests/core/ which will indicate whether the test succeeded. It assumes that you are using the default db directory /data/db which it clears between tests and it will log the start time for each test in smoke_logs/smoke_list.log.


