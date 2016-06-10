### Building Minimal Notebook

Minimal Notebook has been built and tested on Ubuntu 16.04 Linux on z Systems.

_**General Notes:**_  
i) _When following the steps below please use a standard permission user unless otherwise specified._

ii) _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

### Build Minimal Notebook

The following build instructions have been tested on Ubuntu 16.04 Linux on z Systems.

### Step 1: Install dependencies

```
sudo apt-get update
sudo apt-get install -y python3-pip python3-dev wget git
sudo apt-get clean
sudo rm -rf /var/lib/apt/lists/* 
```

### Step 2: Checkout docker stacks, prerequisite to build Minimal notebook

```
cd /<source_root>/
git clone https://github.com/jupyter/docker-stacks
```

### Step 2: Set environment variables 

```    
export CONDA_DIR=/opt/conda
export PATH=$CONDA_DIR/bin:$PATH
export SHELL=/bin/bash
export NB_USER=jovyan
export NB_UID=1000
export LC_ALL=en_US.UTF-8
export LANG=en_US.UTF-8
export LANGUAGE=en_US.UTF-8
export DEBIAN_FRONTEND noninteractive
export PATH=$PATH:/home/$NB_USER/.local/bin

```        

### Step 3: Install Notebook

* Create jovyan user with UID=1000 and in the 'users' group

```
sudo useradd -m -s /bin/bash -N -u $NB_UID $NB_USER
sudo mkdir -p /opt/conda
sudo chown jovyan /opt/conda 
sudo chown jovyan -R /usr/
chown jovyan -R /usr/local/lib/
echo "en_US.UTF-8 UTF-8" > /etc/locale.gen
echo "en_US.UTF-8 UTF-8" > locale-gen
chown jovyan -R /usr/local/lib/python3.5/dist-packages/ 

```

* Setup jovyan home directory 

```
mkdir /home/$NB_USER/work
mkdir /home/$NB_USER/.jupyter
mkdir /home/$NB_USER/.local
echo "cacert=/etc/ssl/certs/ca-certificates.crt" > /home/NB_USER/.curlrc
```

* Install Jupyter notebook 

```
cd /tmp
pip3 install --upgrade pip
export PATH=$PATH:/home/$NB_USER/.local/bin
sudo pip install 'notebook==4.2'

```
      
* Install JupyterHub to get the jupyterhub-singleuser startup script
``` 
sudo pip install 'jupyterhub==0.5'
```

* Start notebook service

```
cd /home/$NB_USER/work
sh ./start-notebook.sh
```
* Add local files as late as possible to avoid cache busting

```
sudo cp /<source_root>/start-notebook.sh /usr/local/bin/
sudo cp /<source_root>/start-singleuser.sh /usr/local/bin/
sudo cp /<source_root>/jupyter_notebook_config.py /home/$NB_USER/.jupyter/
sudo chown -R $NB_USER:users /home/$NB_USER/.jupyter
```

