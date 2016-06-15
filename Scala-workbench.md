# Building Scala-Workbench for Ubuntu 16.04

The following build instructions have been tested on Ubuntu 16.04 Linux on z Systems.

_**General Notes:**_ 	 
_i) When following the steps below please use a standard permission user unless otherwise specified._

_ii) A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._ 

### Part 1: Build Minimal Notebook

### Step 1: Install dependencies

```
apt-get update
apt-get install -y sudo locales-all vim
apt-get clean
rm -rf /var/lib/apt/lists/*
```
### Step 2: Set environment variables and add test user with UID=1000 and in the 'users' group

```    
export NB_USER=test
export NB_UID=1000
useradd -m -s /bin/bash -N -u $NB_UID $NB_USER 
su - test
```        
_**Note:**_ Add `test` user to `/etc/sudoers` file.

### Step 3: Install dependencies

```
sudo apt-get update
sudo apt-get install -y python3-pip python3-dev wget git 
```

### Step 4: Set environment variables for logged in user (e.g. root, test)

```
export CONDA_DIR=/opt/conda
export PATH=$CONDA_DIR/bin:$PATH
export SHELL=/bin/bash
export LC_ALL=en_US.UTF-8
export LANG=en_US.UTF-8
export LANGUAGE=en_US.UTF-8
export DEBIAN_FRONTEND noninteractive
export NB_USER=test
export NB_UID=1000
export PATH=$PATH:/home/$NB_USER/.local/bin
```
### Step 5: Checkout docker stacks, prerequisite to build Minimal notebook

```
cd /<source_root>/
git clone https://github.com/jupyter/docker-stacks
```

### Step 6: Install Notebook

```
sudo mkdir -p /opt/conda
sudo chown test /opt/conda 
sudo chown test -R /usr/local/lib/python3.5/dist-packages/ 
``` 

* Add `en_US.UTF-8 UTF-8` line to `/etc/locale.gen` and `locale-gen` files.

* Setup test home directory 

```
mkdir /home/$NB_USER/work
mkdir /home/$NB_USER/.jupyter
mkdir /home/$NB_USER/.local
``` 

* Add `cacert=/etc/ssl/certs/ca-certificates.crt` line to `/home/$NB_USER/.curlrc` file.

* Install Jupyter notebook 

```
cd /tmp
sudo pip3 install --upgrade pip

su - root
pip install 'notebook==4.2'
```
      
* Install JupyterHub to get the jupyterhub-singleuser startup script
``` 
pip install 'jupyterhub==0.5'
```

* Add local files as late as possible to avoid cache busting

```
cp /<source_root>/docker-stacks/base-notebook/start-notebook.sh /usr/local/bin/
cp /<source_root>/docker-stacks/base-notebook/start-singleuser.sh /usr/local/bin/
cp /<source_root>/docker-stacks/base-notebook/jupyter_notebook_config.py /home/$NB_USER/.jupyter/
chown -R $NB_USER:users /home/$NB_USER/.jupyter
```

### Part 2: Build Scala Workbench

### Step 1: Checkout Scala Workbench code
```
cd /<source_root>/
git clone https://github.com/zos-spark/scala-workbench
```

### Step 2: Download IBM Java for Ubuntu
	
_**Note:**_ Download [IBM Java ](http://www.ibm.com/developerworks/java/jdk/linux/download.html), follow the instruction to download IBM JDK for 64-bit System Z and move to Linux system.
	
```
chmod +x ibm-java-s390x-sdk-8.0-3.0.bin
```

### Step 3: Setup Java Environment
	
```
mkdir -p /opt/ibm/java
mv ibm-java-s390x-sdk-8.0-3.0.bin /opt/ibm/java/ibm-java-s390x-sdk-8.0-3.0.bin
cp /<source_root>/scala-workbench/installer.properties /opt/ibm/java
chmod -R 755 /opt/ibm/java
cd /opt/ibm/java
./ibm-java-s390x-sdk-8.0-3.0.bin -r installer.properties
rm -Rf /usr/lib/jvm/default-java
mkdir -p /usr/lib/jvm/default-java
ln -s /opt/ibm/java/* /usr/lib/jvm/default-java
update-alternatives --install "/usr/bin/javac" "javac" "/usr/lib/jvm/default-java/bin/javac" 9999
update-alternatives --install "/usr/bin/java" "java" "/usr/lib/jvm/default-java/bin/java" 9999
update-alternatives --set java /usr/lib/jvm/default-java/bin/java
```

### Step 4: Install the build dependencies
	
```
apt-get -y update
apt-get install -y bzip2 ca-certificates sudo locales git vim jed emacs build-essential python-dev unzip libsm6 openjdk-8-jdk pandoc libxrender1 libsnappy-java
apt-get clean 
rm -rf /var/lib/apt/lists/*
```
 
### Step 5: Set following Environment Variables
	
```
export APACHE_SPARK_VERSION=1.5.2
export SPARK_HOME=/usr/local/spark
export R_LIBS_USER=$SPARK_HOME/R/lib
export PYTHONPATH=$SPARK_HOME/python:$SPARK_HOME/python/lib/py4j-0.8.2.1-src.zip
export MESOS_NATIVE_LIBRARY=/usr/local/lib/libmesos.so
export LD_LIBRARY_PATH=/usr/lib/s390x-linux-gnu/
```

### Step 6: Get Apache Spark Hadoop tar and extract it
        
```
cd /<source_root>/
wget -qO - http://d3kbcqa49mib13.cloudfront.net/spark-${APACHE_SPARK_VERSION}-bin-hadoop2.6.tgz | sudo tar -xz -C /usr/local/
cd /usr/local 
ln -s spark-${APACHE_SPARK_VERSION}-bin-hadoop2.6 spark

```

### Step 7: Build mesos and copy its library in /usr/local/lib/
        
```
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-s390x/
apt-get install -y tar wget git build-essential python-dev openjdk-8-jdk libcurl4-nss-dev libsasl2-dev libsasl2-modules maven libapr1-dev libsvn-dev zlib1g-dev libssl-dev
cd /<source_root>/
wget http://mirror.fibergrid.in/apache/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
tar zxvf apache-maven-3.3.9-bin.tar.gz
export PATH=/<source_root>/apache-maven-3.3.9/bin:$PATH
wget http://www.apache.org/dist/mesos/0.28.0/mesos-0.28.0.tar.gz 
tar -zxf mesos-0.28.0.tar.gz
cd mesos-0.28.0
mkdir build
cd build
../configure
cd /<source_root>/mesos-0.28.0/3rdparty/libprocess/3rdparty
git clone https://gist.github.com/BennettSmith/7111094
cat 7111094/0001-Add-generic-GCC-support-for-atomic-operations.patch >> protobuf-2.5.0.patch
cat 7111094/0001-Add-generic-gcc-header-to-Makefile.am.patch >>protobuf-2.5.0.patch
```

* Replace the content of file `/<source_root>/mesos-0.28.0/3rdparty/leveldb-1.4.patch` by the content of this [link](https://github.com/meerabo-IBM/test/wiki/leveldb.patch)

* Add the  include statement `#include <syscall.h>` in file `/<source_root>/mesos-0.28.0/src/linux/fs.cpp`

* Run make command

_**Note:**_ This make command will fail and throw some error related to `zookeeper`.
```
cd /<source_root>/mesos-0.28.0/build
make
```

* Apply patch and build mesos again
```
cd /<source_root>/mesos-0.28.0/build/3rdparty/zookeeper-3.4.5/src/c
wget https://issues.apache.org/jira/secure/attachment/12570030/mt_adaptor.c.patch 
patch src/mt_adaptor.c mt_adaptor.c.patch
cd /<source_root>/mesos-0.28.0/build
make
cp /<source_root>/mesos-0.28.0/build/src/.libs/libmesos.so /usr/local/lib/
```

### Step 8: Prepare System-z Patch for Spark libs

```
mkdir -p /opt/sparkkernel
mkdir -p /opt/ibm/zspark_skmaster/
cd /<source_root>/
wget -q https://github.com/zos-spark/scala-workbench/releases/download/v1.0.0/spark-kernel-0.1.5-SNAPSHOT_zOS.zip
unzip spark-kernel-0.1.5-SNAPSHOT_zOS.zip -d /opt/ibm/zspark_skmaster/
rm spark-kernel-0.1.5-SNAPSHOT_zOS.zip 
```

### Step 9: Update spark-assembly-1.5.2-hadoop2.6.0.jar for s390x 
      
_**Note:**_
1. Download IBM_Spark_DK_1.5.2.0_zOS_s390x.tar(302MB) file in `/<source_root>/` from the [ link ](https://www.ibm.com/developerworks/java/jdk/spark/).   
2. Extract the tar file and update spark-assembly-1.5.2-hadoop2.6.0.jar for s390x

```shell
cd /<source_root>/
tar -xvf IBM_Spark_DK_1.5.2.0_zOS_s390x.tar
mkdir jar_tmp 
cp spark-dk-1.5.2/spark/lib/spark-assembly-1.5.2-hadoop2.6.0.jar jar_tmp 
cd jar_tmp 
jar xf spark-assembly-1.5.2-hadoop2.6.0.jar
mkdir ./org/xerial/snappy/native/Linux/s390x
cp /usr/lib/s390x-linux-gnu/jni/libsnappyjava.so ./org/xerial/snappy/native/Linux/s390x/
jar uf spark-assembly-1.5.2-hadoop2.6.0.jar org/xerial/snappy/native/Linux/s390x/libsnappyjava.so
cp spark-assembly-1.5.2-hadoop2.6.0.jar /<source_root>/
cd /<source_root>/
rm -rf spark-dk-1.5.2
rm -f IBM_Spark_DK_1.5.2.0_zOS_s390x.tar
```

### Step 10: Replace Spark stack w/Spark-Assembly jar files from zOS Build
        
```
cp /<source_root>/spark-assembly-1.5.2-hadoop2.6.0.jar /usr/local/spark/lib/spark-assembly-1.5.2-hadoop2.6.0.jar
cp /<source_root>/spark-assembly-1.5.2-hadoop2.6.0.jar /opt/ibm/zspark_skmaster/spark-kernel/lib/spark-assembly-1.5.2-hadoop2.6.0.jar
mv /opt/ibm/zspark_skmaster/spark-kernel/* /opt/sparkkernel/
chmod +x /opt/sparkkernel
chmod +x /opt/sparkkernel/bin/spark-kernel
```

### Step 11: Install some more dependencies
       
```
apt-get install -y libfreetype6-dev libblas-dev liblapack-dev libatlas-base-dev gfortran libpng-dev libjpeg8-dev pkg-config
apt-get clean 
rm -rf /var/lib/apt/lists/*
```

### Step 12: Set some permissions for user test
        
```
chown -R test /usr/local/lib/python3.5/
chmod +x /usr/local/lib/python3.5/
```

### Step 13: Install Python 3 packages, Python 2 packages and kernel spec

```
pip install ipywidgets pandas matplotlib scipy seaborn scikit-learn virtualenv
mkdir -p $CONDA_DIR/envs 
cd $CONDA_DIR/envs && sudo virtualenv python2 
virtualenv -p /usr/bin/python2.7 python2 
pip install ipython ipywidgets pandas matplotlib scipy seaborn scikit-learn
bash $CONDA_DIR/envs/python2/bin/activate
```


### Step 14: Create Scala Spark kernel spec

_**Note:**_
Change TMP_SPARK_HOST and TMP_SPARK_PORT mentioned in `/<source_root>/scala-workbench/template/kernel.json.template` to required spark master host IP address and it's port number. Also change user name jovyan to test mentioned in the kernel.json.template file.
 
```
mkdir -p /opt/conda/share/jupyter/kernels/scala
cp /<source_root>/scala-workbench/template/kernel.json.template /opt/conda/share/jupyter/kernels/scala/kernel.json
mkdir -p /home/$NB_USER/.ipython/kernels/scala/ 
cp /<source_root>/scala-workbench/template/kernel.json.template /home/$NB_USER/.ipython/kernels/scala/kernel.json

```

### Step 15: Install npm and bower
  
```
cd /<source_root>/
apt-get install -y curl npm 
curl --silent --location https://deb.nodesource.com/setup_0.12 | sudo bash - 
apt-get install --yes nodejs 
npm install -g bower
```

### Step 16: Install dashboard layout and preview within Jupyter Notebook

```
cd /<source_root>/
python3 -m pip install ipykernel 
python3 -m ipykernel install --user
pip install notebook==4.2 
pip install jupyter_dashboards 
jupyter-dashboards quick-setup
pip install jupyter_declarativewidgets 
jupyter declarativewidgets quick-setup
pip install ipywidgets 
jupyter nbextension enable --py widgetsnbextension
pip install jupyter_cms 
jupyter cms quick-setup
pip install jupyter_dashboards_bundlers 
jupyter dashboards_bundlers quick-setup
pip install pymongo
su - test
```

### Part 3: Start scala-workbench in a docker container

_**Note:**_ Below steps are performed on host.

### Step 1: Commit docker container

```
docker commit <container_id> <Image_name>
```

### Step 2: Run below Dockerfile using following command

```
docker build --tag scala_workbench .
```
_**Note:**_  Use image_name with image generated from step 1.
* Dockerfile

```shell
FROM <image_name>:latest
USER root
RUN chown -R test:users /home/test/.jupyter
RUN chown -R test:users /home/test/.ipython
USER test

ENV SPARK_HOME /usr/local/spark
ENV R_LIBS_USER $SPARK_HOME/R/lib
ENV PYTHONPATH $SPARK_HOME/python:$SPARK_HOME/python/lib/py4j-0.8.2.1-src.zip
ENV MESOS_NATIVE_LIBRARY /usr/local/lib/libmesos.so

EXPOSE 8888
WORKDIR /home/test/work
ENTRYPOINT ["bash", "--"]
CMD ["start-notebook.sh"]
```

### Step 3: Clone scala-workbench source and replace docker-compose.yml file with below content

```
cd /<source_root>/
git clone https://github.com/zos-spark/scala-workbench
```

* docker-compose.yml

```shell
# (c) Copyright IBM Corp. 2016.  All Rights Reserved.
# Distributed under the terms of the Modified BSD License.

version: "2"

services:
  notebook:
    image: scala_workbench:latest
    container_name: scala_container
    command: >
      start-notebook.sh
      --port=${WORKBOOK_PORT}
    network_mode: "host"
    environment:
      IBM_JAVA_OPTIONS: "-Dlog4j.configurationFile=/home/test/work/log4j.properties"
    volumes:
      - "work:/home/test/work"
volumes:
  work:
```

### Step 4: Set SPARK_HOST and start notebook in scala container
_**Note:**_ Follow docker compose steps from [link](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-14-04) if it is not installed.
```
cd /<source_root>/scala-workbench/
export SPARK_HOST=<spark_master_ip_address>
./start.sh
```
