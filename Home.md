# Building Ansible

Ansible 2.0 has been ported to Linux on IBM z Systems. The following build instructions have been tested on RHEL 6, RHEL 7.1, SLES 11.3, and SLES 12.0

_**General Notes:**_  
i) _When following the steps below please use a standard permission user unless otherwise specified._

ii) _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

##### Step 1: Install the build dependencies
 **Dependencies Installation Notes:**

* For RHEL6.6 and RHEL7.1:
```
sudo yum install -y  git unzip
```

* For SLES11 and SLES12:
```
 sudo zypper install -y git-core unzip
```

##### Step 2: Export required go environment variables
```
 export GOPATH=/<source_root>
 export CGO_LDFLAGS="-L /lib64 -l pthread"
```

##### Step 3: Create a required Consul directory structure and change the directory
```
 mkdir -p $GOPATH/src/github.com/hashicorp/
 cd $GOPATH/src/github.com/hashicorp/
```
##### Step 4: Checkout the code from repository
```
 git clone https://github.com/hashicorp/consul.git
 cd $GOPATH/src/github.com/hashicorp/consul
 git checkout v0.5.2
```
##### Step 5: Build consul
```
 make
```
##### Step 6: Create a Consul Web UI directory and change the directory
```
 mkdir $GOPATH/consul_web_ui
 cd $GOPATH/consul_web_ui
```
##### Step 7: Download Consul Web UI zipped source code and unzip it
```
 wget https://releases.hashicorp.com/consul/0.5.2/consul_0.5.2_web_ui.zip
 unzip $GOPATH/consul_web_ui/consul_0.5.2_web_ui.zip
```
##### Step 8: Change working directory back to Consul
```
 cd $GOPATH/src/github.com/hashicorp/consul
```

##### Step 9: Run a Consul server
_Note:_ To start a Consul server, you need to pass few mandatory configuration parameters while starting a server. It can be passed using _server.json_ file. The sample _server.json_ file looks like following :

```
{
  "datacenter": "<your-datacenter-name>",
  "data_dir": "/opt/consulserver",
  "log_level": "INFO",
  "node_name": "<your-server-node-name>",
  "server": true,
  "bootstrap": true,
  "ports" : {

    "dns" : -1,
    "http" : <http-port>,
    "rpc" : <RPC-port>,
    "serf_lan" : <LAN-port>,
    "serf_wan" : <WAN-port>,
    "server" : <internal-consul-port>
  }
}
```
_To read more about server configuration parameters, please refer [this](https://www.consul.io/docs/agent/options.html)_.

```
 sudo bin/consul agent -config-dir=/<path-to-server.json-file>/server.json
```
##### Step 10: Run a Consul agent
_Note:_ To start a Consul agent, you need to pass few mandatory configuration parameters while starting an agent. It can be passed using _agent.json_ file. The sample _agent.json_ file looks like following :

```
{
  "datacenter": "<your-datacenter-name>",
  "data_dir": "/opt/consulclient",
  "log_level": "INFO",
  "node_name": "<your-client-node-name>",
  "ui_dir": "<path-to-ui-dir-until-index.html>"
  "client_addr": "0.0.0.0",
  "ports" : {

    "dns" : -1,
    "http" : <http-port>,
    "rpc" : <RPC-port>,
    "serf_lan" : <LAN-port>,
    "serf_wan" : <WAN-port>,
    "server" : <internal-consul-port>
  },
  "start_join" : [
   "<consul-server-ip-address>:<LAN-port-of-consul-server>"
   ]
}
```
_To read more about client configuration parameters, please refer [this](https://www.consul.io/docs/agent/options.html)_.

```
 sudo  -config-dir=/<path-to-server.json-file>/agent.json
```

##### Step 11: Access Consul web user interface from browser
```
 http://<consul-agent-host-ip>:<http-port>/ui/ 
```
_Note:_ To register a new service, refer "Register a new service" section of [this](http://www.mammatustech.com/consul-service-discovery-and-health-for-microservices-architecture-tutorial).

#### References:
https://www.consul.io/  
https://github.com/hashicorp/consul
