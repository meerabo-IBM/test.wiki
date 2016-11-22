# Building Openstack-Keystone [Openstack - Mitaka Release ]

The following build instructions have been tested with Keystone Project of Openstack Mitaka release on RHEL 7.2, SLES12-SP1 and Ubuntu 16.04 and Ubuntu 16.10 on IBM z Systems.


### Step 1 : Install the Dependencies
Following are the build dependencies for Openstack-Keystone project. This guide follows deployment instructions of Mitaka release.

**RHEL 7.2**

		yum install gcc git python-setuptools python-lxml curl python-ldap sqlite-devel openldap-devel python-devel libxslt-devel openssl-devel MySQL-python net-tools libffi-devel which openssl httpd memcached python-memcached mod_wsgi apache2-devel python-xml mariadb mariadb-server

**SLES12-SP1:**

		zypper install gcc git-core python-setuptools python-lxml curl python-ldap sqlite-devel openldap2-devel python-devel libxslt-devel openssl-devel python-mysql net-tools libffi-devel which openssl apache2 apache2-devel python-xml mariadb

**Ubuntu 16.04:**

    apt-get update 
    apt-get install -y build-essential libncurses-dev git wget cmake gcc make tar libpcre3-dev bison scons libboost-dev libboost-program-options-dev openssl dh-autoreconf libssl-dev python-setuptools python-lxml curl python-ldap python-dev libxslt-dev net-tools libffi-dev apache2-dev python-mysqldb apache2 libapache2-mod-wsgi mysql-server

* Install ```pip``` using below command.

        easy_install pip

#### For Ubuntu 16.04/SLES 12-SP1 only

* Few packages that are missing from Ubuntu 16.04/SLES 12-SP1 repo, which are mod_wsgi, python-memcached, functools32 can be installed using pip.

        pip install mod_wsgi python-memcached functools32

### Step 2 : Configure and start MariaDB server
Below are the instructions to configure MariaDB to support OpenStack 

**Edit Conf File**  

* Add the following content to **/etc/my.cnf** file of MariaDB. In the [mysqld] section, set the following keys to enable useful options and the UTF-8 character set (Only for RHEL 7.2):

        [mysqld]
        default-storage-engine = innodb
        innodb_file_per_table
        collation-server = utf8_general_ci
        init-connect = 'SET NAMES utf8'
        character-set-server = utf8

* Initialize MariaDB server

RHEL 7.2/SLES 12-SP1 
```
/usr/bin/mysql_install_db --user=mysql
```

Ubuntu 16.04
```
/usr/sbin/mysqld --initialize --user=mysql --datadir=/var/lib/mysql/data
```

* Start MariaDB/MySql service.

```
mkdir -p  /var/log/mysql(For SLES 12-SP1)
/usr/bin/mysqld_safe --user=mysql & 
```

## Step 3 : Create Databases and Grant Privileges

#### Note:   
*   ```<KEYSTONE_HOST_IP>```- IP of your machine where you are installing Keystone Service.
*   ```<DB_HOST> ``` - IP or HostName of machine,where the MariaDB service is running.
*   ```<KEYSTONE_DBPASS>``` -  database password for keystone.
*   ```<PASSWORD>``` - database password for root user.

Follow below instruction to create keystone database and grant required privileges.

* Connect to mysql using your credentials. Below is the sample instruction to connect to database.

        mysql -u root  -p <PASSWORD> -h <DB_HOST> 

*  Create Database, Grant privileges and exit

        CREATE DATABASE keystone;
        GRANT ALL PRIVILEGES ON keystone.* TO 'keystone'@'%' IDENTIFIED BY '<KEYSTONE_DBPASS>';
        GRANT ALL PRIVILEGES ON keystone.* TO 'keystone'@'localhost' IDENTIFIED BY '<KEYSTONE_DBPASS>';
	    exit

## Step 4 : Cloning the repos and Installing Keystone
* Clone Keystone repository and checkout the branch - stable/mitaka.

        git clone --branch stable/mitaka https://github.com/openstack/keystone.git

* Install Keystone 

        cd keystone/
        pip install -r requirements.txt
        pip install -r test-requirements.txt 
        python setup.py install
      
## Step 5 : Configure Keystone
* Configure Keystone by following below instructions.

        cp -r etc/ /etc/keystone
        cd /etc/keystone/
        mv keystone.conf.sample keystone.conf
        mv logging.conf.sample logging.conf
        vi keystone.conf

* Edit **keystone.conf** file. Add the contents in the respective sections.
	
    	[DEFAULT]
    	verbose = True
    	admin_token=ADMIN
    	
    	[revoke]
    	driver = sql
    
    	[database]
    	connection = mysql://keystone:<KEYSTONE_DBPASS>@<DB_HOST>/keystone
    
    	[token]
    	provider = uuid
    	driver = sql
    	
    	[memcache]
        servers = <KEYSTONE_HOST_IP>:11211

* Populate Keystone Database

        keystone-manage db_sync
        
**Note**:   
Value of **admin_token** in [default] section can be any random string which is used later.
        
## Step 6 : Start Keystone Service

In Mitaka, the keystone project deprecates Eventlet in favor of a WSGI server. This guide uses the Apache HTTP server with mod_wsgi to serve keystone requests on ports 5000 and 35357. 
Follow below instructions to enable wsgi to serve keystone requests.

#### Edit httpd.conf:

Conf  locations and content to be added is different on RHEL 7.2, SLES 12-SP1 and Ubuntu 16.04.

**RHEL 7.2:**

        vi /etc/httpd/conf/httpd.conf

Add following Content at the end of file

	    ServerName <KEYSTONE_HOST_IP>
        Include /etc/httpd/sites-enabled/

**SLES12-SP1:**

        vi /etc/apache2/httpd.conf
        
Add following Content at the end of file

	    ServerName <KEYSTONE_HOST_IP>
	    Include /etc/apache2/sites-enabled/
        LoadModule wsgi_module /usr/lib64/python2.7/site-packages/mod_wsgi/server/mod_wsgi-py27.so


Comment out the following line if exist

        Include /etc/apache2/sysconfig.d/include.conf


**Ubuntu 16.04:**

        vi /etc/apache2/apache2.conf
        
Add following Content at the end of file

	    ServerName <KEYSTONE_HOST_IP>

#### Add wsgi-keystone.conf
wsgi-keystone.conf content is different on RHEL 7.2, SLES12-SP1 and Ubuntu 16.04 due to difference in apache installation.

**RHEL 7.2:**

        cd /etc/httpd/
        mkdir sites-available
        mkdir sites-enabled
        cd sites-available/
        vi wsgi-keystone.conf


Add following Content to the file
```
		Listen 5000
		Listen 35357
<VirtualHost *:5000>  
	WSGIDaemonProcess keystone-public processes=5 threads=1  
	WSGIProcessGroup keystone-public  
	WSGIScriptAlias / /var/www/cgi-bin/keystone/main  
	WSGIApplicationGroup %{GLOBAL}  
	WSGIPassAuthorization On  
	<IfVersion >= 2.4>  
	  ErrorLogFormat "%{cu}t %M"  
	</IfVersion>  
	LogLevel info  
	ErrorLog /var/log/httpd/keystone-error.log  
	CustomLog /var/log/httpd/keystone-access.log combined  
</VirtualHost>  

<VirtualHost *:35357>
	WSGIDaemonProcess keystone-admin processes=5 threads=1  
	WSGIProcessGroup keystone-admin  
	WSGIScriptAlias / /var/www/cgi-bin/keystone/admin  
	WSGIApplicationGroup %{GLOBAL}  
	WSGIPassAuthorization On  
	<IfVersion >= 2.4>  
	  ErrorLogFormat "%{cu}t %M"  
	</IfVersion>  
	LogLevel info  
	ErrorLog /var/log/httpd/keystone-error.log  
	CustomLog /var/log/httpd/keystone-access.log combined  
</VirtualHost>		
```
**SLES12-SP1:**

            cd /etc/apache2/
            mkdir sites-available
            mkdir sites-enabled
            cd sites-available/
            vi wsgi-keystone.conf

Add following Content to the file
```
		Listen 5000
		Listen 35357
<VirtualHost *:5000>  
	WSGIDaemonProcess keystone-public processes=5 threads=1  
	WSGIProcessGroup keystone-public  
	WSGIScriptAlias / /var/www/cgi-bin/keystone/main  
	WSGIApplicationGroup %{GLOBAL}  
	WSGIPassAuthorization On  
	LogLevel info  
	ErrorLog /var/log/apache2/keystone-error.log  
	CustomLog /var/log/apache2/keystone-access.log combined  
			
	<Directory /var/www/cgi-bin/keystone>  
		Options Indexes FollowSymLinks MultiViews  
		AllowOverride all  
		Require all granted  
	</Directory>  
</VirtualHost>  

<VirtualHost *:35357>  
	WSGIDaemonProcess keystone-admin processes=5 threads=1  
	WSGIProcessGroup keystone-admin  
	WSGIScriptAlias / /var/www/cgi-bin/keystone/admin  
	WSGIApplicationGroup %{GLOBAL}  
	WSGIPassAuthorization On  
	LogLevel info  
	ErrorLog /var/log/apache2/keystone-error.log  
	CustomLog /var/log/apache2/keystone-access.log combined  
				
	<Directory /var/www/cgi-bin/keystone>  
		Options Indexes FollowSymLinks MultiViews  
		AllowOverride all  
		Require all granted  
	</Directory>  
</VirtualHost>
```
**ubuntu 16.04:**

            cd /etc/apache2/
            mkdir -p sites-available
            mkdir -p sites-enabled
            cd sites-available/
            vi wsgi-keystone.conf

Add following Content to the file
```
          Listen 5000
          Listen 35357

<VirtualHost *:5000>
    WSGIDaemonProcess keystone-public processes=5 threads=1  
    WSGIProcessGroup keystone-public  
    WSGIScriptAlias / /var/www/cgi-bin/keystone/main  
    WSGIApplicationGroup %{GLOBAL}  
    WSGIPassAuthorization On  
    <IfVersion >= 2.4>  
      ErrorLogFormat "%{cu}t %M"  
    </IfVersion>  
    LogLevel info  
    ErrorLog /var/log/apache2/keystone-error.log  
    CustomLog /var/log/apache2/keystone-access.log combined  
</VirtualHost>  

<VirtualHost *:35357>
    WSGIDaemonProcess keystone-admin processes=5 threads=1  
    WSGIProcessGroup keystone-admin  
    WSGIScriptAlias / /var/www/cgi-bin/keystone/admin  
    WSGIApplicationGroup %{GLOBAL}  
    WSGIPassAuthorization On  
    <IfVersion >= 2.4>  
      ErrorLogFormat "%{cu}t %M"  
    </IfVersion>  
    LogLevel info  
    ErrorLog /var/log/apache2/keystone-error.log  
    CustomLog /var/log/apache2/keystone-access.log combined  
</VirtualHost>  
```		
#### Enable the Identity service virtual host

**RHEL 7.2:**

        ln -s /etc/httpd/sites-available/wsgi-keystone.conf /etc/httpd/sites-enabled

**SLES12-SP1/Ubuntu 16.04:**

        ln -s /etc/apache2/sites-available/wsgi-keystone.conf /etc/apache2/sites-enabled

#### Create the directory structure for the WSGI components

        mkdir -p /var/www/cgi-bin/keystone

#### Copy the WSGI components from the upstream repository into this directory

        curl http://git.openstack.org/cgit/openstack/keystone/plain/httpd/keystone.py?h=stable/mitaka   | tee /var/www/cgi-bin/keystone/main /var/www/cgi-bin/keystone/admin

#### Adjust permissions on this directory and the files in it
 
        chmod 755 /var/www/cgi-bin/keystone/*

#### Start apache service
This command internally starts keystone service.

**RHEl 7.2/SLES 12-SP1**:

        /usr/sbin/httpd
        
**Ubuntu 16.04**:

        service apache2 start

**Note**:   
apache2 requires change in ulimit, if ulimit is not changeble then comment ulimit section in `/usr/sbin/apache2ctl` file and restart apache.
        
## Step 7 : Create the Service entity and API endpoint
1. Export **os-token**(which is nothing but admin_token,set in keystone.conf), **os-endpoint**
        

        export OS_SERVICE_TOKEN=ADMIN
        export OS_SERVICE_ENDPOINT=http://<KEYSTONE_HOST_IP>:35357/v2.0/


2. The Identity service manages a catalog of services in your OpenStack environment. Services use this catalog to determine the other services available in your environment.Follow below steps to create endpoints and service.

        keystone service-create --name=keystone --type=identity --description="Keystone Identity Service"
        
        keystone endpoint-create --service=keystone --publicurl=http://<KEYSTONE_HOST_IP>:5000/v2.0 --internalurl=http://<KEYSTONE_HOST_IP>:5000/v2.0 --adminurl=http://<KEYSTONE_HOST_IP>:35357/v2.0

## Step 8 : Create projects, users, and roles

The Identity service provides authentication services for each OpenStack service. The authentication service uses a combination of tenants, users, and roles.

        keystone tenant-create --name=admin
        keystone tenant-create --name=service --description="Service Tenant"
        keystone user-create --name=admin --tenant=admin --pass=ADMIN
        keystone role-create --name=admin
        keystone user-role-add --user=admin --tenant=admin --role=admin

### Step 9 : Verify Installation

You can verify Installation of Keystone by following below steps.

        unset OS_SERVICE_TOKEN OS_SERVICE_ENDPOINT
        export OS_USERNAME=admin
        export OS_PASSWORD=ADMIN
        export OS_TENANT_NAME=admin
        export OS_AUTH_URL=http://<KEYSTONE_HOST_IP>:5000/v2.0

Run any keystone command and check if it succeeds.For example
    
        keystone token-get
        
### References:
http://docs.openstack.org/kilo/install-guide/install/apt/content/ch_keystone.html  
https://fosskb.wordpress.com/2014/09/09/installing-openstack-keystone-juno-on-freebsd-10-0/  
http://docs.openstack.org/developer/keystone/installing.html  
https://ask.openstack.org/en/question/91592/mitaka-on-1604-xenial-and-mysqls-new-default-utf8mb4-charset/