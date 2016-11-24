# Building Pause

The instructions provided below specify the steps to build Pause Version v1.3.7 on IBM z Systems for RHEL 7, SLES 12-SP1 and Ubuntu 16.04.


### Prerequisites:
  * Docker
  -- Instructions for installing Docker can be found [here](https://www.ibm.com/developerworks/linux/linux390/docker.html).

### _**General Note:**_

* When following the steps below please use a standard permission user unless otherwise specified.

* A directory /\<source_root\>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it.

* Run below steps on a single host machine.


### Step 1: Install the dependencies

Following are the build dependencies for Pause. This guide follows deployment instructions of Pause v1.3.7.
   
* RHEL 7.2
    ```
        $ sudo yum install --nogpgcheck -y git gcc gcc-c++ which make
    ```
* SLES 12-SP1
    ```
        $ sudo zypper install -y git gcc gcc-c++ which make
    ```
* Ubuntu 16.04
    ```
        $ sudo apt-get install -y git make gcc
    ```


### Step 2: Clone the source code for kubernetes

    ``` 
        $ cd /<source_root>/
        $ git clone https://github.com/kubernetes/kubernetes.git
        $ cd /<source_root>/kubernetes
        $ git checkout v1.3.7
        $ cd /<source_root>/kubernetes/build/pause 
    ```
 
### Step 3: Build Pause

    ```
        $ gcc -o pause-s390x pause.c
    ```

### Step 4: Create `gcr.io/google_containers/pause-s390x:3.0` image using below Dockerfile.

   **Command To create Pause Image with manually created Dockerfile**
   ```
        $ docker build --tag gcr.io/google_containers/pause-s390x:3.0 .
        
   ```
   **Dockerfile for docker version below 1.9**
   ```
   #Dockerfile to create pause image
   FROM rhel7/sles12/Ubuntu/scratch
   COPY pause-s390x /pause
   ENTRYPOINT ["/pause"]
   ```