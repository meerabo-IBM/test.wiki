_*Note:* Changes described below are for Apache Cassandra 2.2.3 with respect to Apache Cassandra 2.1.11 recipe file._  

1. Step 1 Dependency installation step has been changed to include some additional dependencies for RHEL7 and SLES12 needed for Apache Cassandra 2.2.3.  
  
  * For RHEL 7 Additional dependencies are:
  ```
    libXt-devel libX11-devel
```  
  * For SLES12 additional dependencies are:
  ```
    libXt-devel libX11-devel unzip xorg-x11-proto-devel xorg-x11-devel alsa-devel cups-devel
```  

2. Step 5 Modified Apache Cassandra source path and removed older version of `snappy-java-1.1.1.7.jar` file.

3. Step 6 Added steps to build jna, applied patch `11054-3.0.patch` and incremented key_cache and Heap size in `cassandra.yaml` and `cassandra-env.sh` to run test case successfully.

_*Note:* Changes described below are for Apache Cassandra 2.1.13 with respect to Apache Cassandra 2.1.11 recipe file._

1. Step 5 Modified Apache Cassandra source path, format change and deleted extra descriptions.

2. Step 6 Splitted in two steps, added unit test run in separate steps.

3. Step 7 Added patch 11214-cassandra-3.0.txt and incremented key_cache size in `cassandra.yaml`  file to run `NativeCellTest` and `KeyCacheCqlTest` successfully.

