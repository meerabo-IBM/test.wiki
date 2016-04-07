# Building etcd

etcd v2.3.1 has been successfully built and tested for Linux on z Systems. The following instructions can be used for RHEL 7.1 , SLES 12 and UBUNTU.

_**General Notes:**_ 	 
i) _When following the steps below please use a standard permission user unless otherwise specified._

ii) _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

### Prerequisites (for RHEL 7.1 and SLES 12)
  * Go
  -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go).

### Building etcd
1. (For UBUNTU System) Use the following commands to obtain dependencies
   
    ```shell
    sudo apt-get update
    
    sudo apt-get install wget golang
    ```
2. Get etcd v2.3.1 source code from github
    ```
    cd /<source_root>/
    $ wget https://github.com/coreos/etcd/archive/v2.3.1.tar.gz
    ```

3. Untar and cd to the work directory
    ```
    $ tar zxvf v2.3.1.tar.gz
    ```

4. Check go version
    ```
    $ go version
    ```

5. You will need to change:
   Two files from folder  `/<source_root>/etcd-2.3.1/etcdmain/`. This will give support for Z System otherwise the etcd service cluster will exit with error "unsupported architecture; unreliable, unstable".
    
    i) Update the file `/<source_root>/etcd-2.3.1/etcdmain/etcd_phony.go` to 


    ```shell
    // +build !amd64,!s390x
    ```
    
     instead of 
     
     ```shell
    // +build !amd64`
     ```


    ii) Update the file `/<source_root>/etcd-2.3.1/etcdmain/etcd.go` to 

    
    ```shell
    // +build amd64 s390x
    ```
    instead of
    
    ```shell
    // +build amd64
    ```
6. Build etcd
    ```
    cd /<source_root>/etcd-2.3.1
    $ ./build
    ```

7. Test etcd

  First start a single-member cluster of etcd:

    ```
    cd /<source_root>/etcd-2.3.1
    $ ./bin/etcd
    ```

  This will bring up etcd listening on port 2379 for client communication and on port 2380 for server-to-server communication.
 
  Next, let's set a single key, and then retrieve it:

    ```
    $ curl -L http://127.0.0.1:2379/v2/keys/mykey -XPUT -d value="this is awesome"
    $ curl -L http://127.0.0.1:2379/v2/keys/mykey
    ```

  You have successfully started an etcd and written a key to the store.
Â 
### References:
https://coreos.com/etcd/