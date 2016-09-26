# Building Kubernetes

The instructions provided below specify the steps to build Pause Version v1.3.7 on Linux on the IBM z Systems for RHEL 7, SLES 12 and Ubuntu 16.04.


### Prerequisites:
  * Docker
  -- Instructions for installing Docker can be found [here](https://www.ibm.com/developerworks/linux/linux390/docker.html).

### _**General Note:**_
i)  _When following the steps below please use a standard permission user unless otherwise specified._

ii) _A directory /\<source_root\>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Building Pause
1. Install following dependencies
   
   For RHEL7
    ```
        $ sudo yum install --nogpgcheck -y git gcc gcc-c++ which make
    ```
   For SLES12
    ```
        $ sudo zypper install -y git gcc gcc-c++ which make
    ```
   For Ubuntu 16.04
    ```
        $ sudo apt-get install -y git make gcc wget tar flex subversion binutils-dev bzip2 build-essential vim golang-go
    ```


2. Clone the source code for kubernetes
    ``` 
        $ cd /<source_root>/
        $ git clone https://github.com/kubernetes/kubernetes.git
        $ cd /<source_root>/kubernetes
        $ git checkout v1.3.7
        $ cd /<source_root>/kubernetes/build/pause 
    ```
 
3. Build Pause

    ```
        $ mkdir bin
        $ gcc -o bin/pause-s390x pause.c
    ```


4. Create `gcr.io/google_containers/pause-s390x:3.0` image using `kubernetes/build/pause/Dockerfile` if docker version is 1.9 or above and Use below Dockerfile if docker version is below 1.9.

   **Command To create Pause Image with Dockerfile from repository**
   ```
        $ docker build --build-arg ARCH=s390x --tag gcr.io/google_containers/pause-s390x:3.0 .
   ```
   **Command To create Pause Image with manually created Dockerfile**
   ```
        $ docker build --tag gcr.io/google_containers/pause-s390x:3.0 .
        
   ```
   **Dockerfile for docker version below 1.9**
   ```
   #Dockerfile to create pause image
   FROM scratch
   ADD bin/pause-s390x /pause
   ENTRYPOINT ["/pause"]
   ```