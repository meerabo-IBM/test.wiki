### Building Apache Cassandra

Apache Cassandra is a scalable and fault-tolerant distributed NoSQL database with support for column indexes and denormalized collections. The stable release of Cassandra 3.0 has been built and tested on Linux on z Systems.

_**General Notes:**_  
i) _When following the steps below please use a standard permission user unless otherwise specified._

ii) _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

### Building Apache Cassandra 3.0 with OpenJDK

The following build instructions have been tested with Apache Cassandra 3.0 on Linux on Z Systems with Java OpenJDK.

### Step 1: Install the dependencies:

* RHEL 7:
```
sudo yum install -y git which java-1.8.0-openjdk-devel.s390x gcc-c++ make automake autoconf libtool libstdc++-static tar wget patch words libXt-devel libX11-devel
```
* SLES12:
```
sudo zypper install -y java-1_7_0-openjdk-devel mercurial zip bzip2 tar ccache gcc git which gcc-c++ make automake autoconf libtool libstdc++-devel tar wget patch words libXt-devel libX11-devel unzip xorg-x11-proto-devel xorg-x11-devel alsa-devel cups-devel git-core ca-certificates-cacert ca-certificates-mozilla alsa-devel libjpeg62-devel giflib-devel curl rpm-build gpg libffi48-devel
```
### Step 2: Set environment variables:
```    
unset JAVA_TOOL_OPTIONS
export LANG="en_US.UTF-8"
export JAVA_TOOL_OPTIONS="-Dfile.encoding=UTF8"
```        
### Step 3: Install Ant:
```
cd /<source_root>/
wget http://archive.apache.org/dist/ant/binaries/apache-ant-1.9.2-bin.tar.gz
tar -xvf apache-ant-1.9.2-bin.tar.gz
cd apache-ant-1.9.2
export ANT_HOME=`pwd`
cd bin
export PATH=$PATH:`pwd`
ant -f fetch.xml -Ddest=system
cd /<source_root>/apache-ant-1.9.2/lib/
wget http://central.maven.org/maven2/org/apache/maven/maven-ant-tasks/2.1.3/maven-ant-tasks-2.1.3.jar
rm maven-artifact-ant-2.0.4-dep.jar
```
### Step 4: Install the latest version of Snappy-Java:
 ```
cd /<source_root>/
git clone https://github.com/xerial/snappy-java.git
cd snappy-java
git checkout develop
export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk (Only for RHEL7)
export JAVA_HOME=/usr/lib64/jvm/java-1.7.0 (Only for SLES12)
make IBM_JDK_7=1 USE_GIT=1 GIT_SNAPPY_BRANCH=master GIT_REPO_URL=https://github.com/google/snappy.git
```
### Step 5: Build OpenJDK 8 on SLES12:
```
mkdir /<source_root>/openjdkathome
cd /<source_root>/openjdkathome
git clone https://github.com/hgomez/obuildfactory.git
```
* Add cpu architecture for z Systems. Edit the file `/<source_root>/openjdkathome/obuildfactory/openjdk8/linux/build.sh`, and add elif block after line no 218 in build_new() function:
```
elif [ "$CPU_BUILD_ARCH" = "s390x" ]; then
    BUILD_PROFILE=linux-s390x-normal-server-release
    EXTRA_FLAGS=$XEXTRA_FLAGS "--with-jvm-variants=zero --with-jvm-interpreter=cpp"
```
* Add elif block after line no 240 in build_new() function:
```
elif [ "$CPU_BUILD_ARCH" = "s390x" ]; then
    BUILD_PROFILE=linux-s390x-normal-server-release
    EXTRA_FLAGS="--with-jvm-variants=zero --with-jvm-interpreter=cpp"
```
* Build OpenJDK
```
cd /<source_root>/openjdkathome
sudo XUSE_NEW_BUILD_SYSTEM=true XBUILD=true  ./obuildfactory/openjdk8/linux/standalone-job.sh  
```
* Export environment variables for java:
```
export JAVA_HOME=/<source_root>/openjdkathome/sources/openjdk8/build/linux-s390x- normal-server-release/jdk
export PATH=/<source_root>/openjdkathome/sources/openjdk8/build/linux-s390x- normal-server-release/jdk/bin/:$PATH
```    
### Step 6: Build and install Apache Cassandra 3.0:
```
cd /<source_root>/
git clone https://github.com/apache/cassandra.git
cd cassandra
git checkout 3.0
```        
* Replace the original Snappy-Java jar file in the lib folder with installed Snappy-Java:
```
rm /<source_root>/cassandra/lib/snappy-java-1.1.1.7.jar
cp /<source_root>/snappy-java/target/snappy-java-1.1.3-SNAPSHOT.jar /<source_root>/cassandra/lib/snappy-java-1.1.3.jar
```    
* Build Apache Cassandra:
```
cd /<source_root>/cassandra
ant
```
    * The Apache Cassandra jar file is available under the bin folder.
 
### Step 7: (Optional) Run the unit tests:

* Build jna:
```
cd /<source_root>/
git clone https://github.com/java-native-access/jna.git
cd jna
ant
cp /<source_root>/jna/build/jna.jar /<source_root>/cassandra/lib/jna.jar
rm /<source_root>/cassandra/lib/jna-4.0.0.jar

```
* Run the Cassandra test suite         
```
cd /<source_root>/cassandra/
ant test
```        
_**Note:**_ 
_At present few test cases are failing, failed test cases are reproduced on x86 except LegacySSTableTest and ClientModeSSTableTest. Try below changes related to system Z to avoid test case failures due to timeout._

*  Patch the code to make it work correctly for Linux on Z. 
```
    wget https://issues.apache.org/jira/secure/attachment/12783543/11054-3.0.patch
    patch -p1 < 11054-3.0.patch 	
```  
*  Uncomment and set the value of heap in `/<source_root>/apache-cassandra-2.2.3-src/conf/cassandra-env.sh` file.
```
    MAX_HEAP_SIZE="4G"
    HEAP_NEWSIZE="1G"
```
*  Set keycache size to 12 MB in `/<source_root>/apache-cassandra-2.2.3-src/conf/cassandra.yaml` file.
```
    key_cache_size_in_mb: 12
``` 
*  Try to run failed test case individually using below command.
```
    e.g.
    ant test -Dtest.name=LeveledCompactionStrategyTest
```
*  Replace time out value in build.xml file as shown below
```
    Older Value:
    <property name="test.timeout" value="60000" />
    <property name="test.long.timeout" value="600000" />
    <property name="test.burn.timeout" value="600000" /> 
    New Value:
    <property name="test.timeout" value="3600000" />
    <property name="test.long.timeout" value="3600000" />
    <property name="test.burn.timeout" value="3600000" /> 
```
*  Replace timeout value in particular test case
```
    e.g. In IndexSummaryManagerTest.java test for function testRedistributeSummaries replace
       
    Old Value:
    @Test(timeout = 10000) 
    New Value:
    @Test(timeout = 30000)
``` 