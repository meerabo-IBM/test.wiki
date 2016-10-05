# Building cosmos

The following build instructions have been tested with cosmos on RHEL7.2 and Ubuntu 16.04 on IBM z Systems.

### Step 1 : Install the Dependencies
Following are the build dependencies for cosmos.

**RHEL7.2**
        
    sudo yum install -y ant wget git tar make gcc gcc-c++ java-1.8.0-openjdk-devel.s390x

*   Install Maven if not installed, for installation steps you can refer [Maven Recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Maven)(For RHEL 7.2).

*   Install Zookeeper if not installed, for installation steps you can refer [Zookeeper Recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Apache-ZooKeeper)(For RHEL 7.2).

**ubuntu 16.04:**

    sudo apt-get update -y
    sudo apt-get install -y maven wget git tar make gcc zookeeper openjdk-8-jdk

## Step 2 : Set environment variables
    
    export MAVEN_OPTS="-Xmx1024m -XX:MaxPermSize=1024m"
    export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-s390x (Ubuntu 16.04)
    export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.102-1.b14.el7_2.s390x (RHEL 7.2)
    export PATH=$JAVA_HOME/bin:$PATH

## Step 3 : Cloning the repos and Installing Accumulo

        mkdir -p /<src_root>/
        cd /<src_root>/
        export WORK_DIR=`pwd`
        git clone https://github.com/apache/accumulo.git

* Install and configure Accumulo 

        cd accumulo
        git checkout rel/1.8.0
        mvn package -DskipDistributions=false -DskipTests -fn  (Without test case)
        mvn package -DskipDistributions=false -fn  (With test case ) (optional)
        cd assemble/target/
        tar xzf accumulo-1.8.0-bin.tar.gz
        cd accumulo-1.8.0
        ./bin/build_native_library.sh
        
## Step 4 : Clone and build cosmos
        
        cd $WORK_DIR
        git clone https://github.com/joshelser/cosmos.git
        cd cosmos
        mvn package

        
### References:
https://github.com/joshelser/cosmos  
https://github.com/apache/accumulo/blob/master/INSTALL.md
