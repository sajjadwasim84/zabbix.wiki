# Welcome to the zabbix wiki!

### Install Apache2/httpd on CentOS 7

**Step1:** 

`sudo yum -y install httpd`

**Step2:** 

`systemctl start httpd`        

`systemctl enable httpd`   

`systemctl status httpd`

### Make HTTP port 80 in the LISTEN state.

**Step3:** 

`netstat -plntu`   
 
`firewall-cmd --add-service={http,https} --permanent`

`firewall-cmd --reload`

### Install and Configure PHP 7.2 on CentOS 7
**Step4:**

`yum -y install epel-release`

`sudo rpm -Uvh https://mirror.webtatic.com/yum/el7/webtatic-release.rpm`

`yum -y install mod_php72w php72w-cli php72w-common php72w-devel php72w-pear php72w-gd php72w-mbstring php72w-mysql php72w-xml php72w-bcmath`

### Edit php.ini with the following values
**Step5:**


` vim /etc/php.ini`

` max_execution_time = 600`

 `max_input_time = 600`

 `memory_limit = 256M`

 `post_max_size = 32M`

 `upload_max_filesize = 16M`

 `date.timezone = US/Pacific`

`systemctl restart httpd`

`systemctl status httpd`

# Install and Configure MariaDB
**Step6:**
`sudo yum -y install mariadb-server`

`systemctl start mariadb`

`systemctl enable mariadb`

`mysql_secure_installation`

### Go to official website of zabbix 
`https://www.zabbix.com/download?zabbix=5.0&os_distribution=centos&os_version=7&db=mysql&ws=apache`

### Install and configure Zabbix server for your platform
**Step7:**

`rpm -Uvh https://repo.zabbix.com/zabbix/5.0/rhel/7/x86_64/zabbix-release-5.0-1.el7.noarch.rpm`

`yum clean all`

`yum install zabbix-server-mysql zabbix-agent`

`yum install centos-release-scl`

Edit file /etc/yum.repos.d/zabbix.repo and enable zabbix-frontend repository.

`[zabbix-frontend]`
`...`
`enabled=1`
`...`

### Install Zabbix frontend packages

`yum install zabbix-web-mysql-scl zabbix-apache-conf-scl`

### we need to create a new database for our Zabbix installation. We will create a new database and user named 'zabbix' with password '1234'

`mysql -uroot -p`

`**password = 1234**`

`mysql> create database zabbix character set utf8 collate utf8_bin;`

`mysql> create user zabbix@localhost identified by '1234';`

`mysql> grant all privileges on zabbix.* to zabbix@localhost;`

`mysql> quit;`


### On Zabbix server host import initial schema and data. You will be prompted to enter your newly created password.

`zcat /usr/share/doc/zabbix-server-mysql*/create.sql.gz | mysql -uzabbix -p zabbix`

### Edit file /etc/zabbix/zabbix_server.conf

`DBPassword=1234`

## Edit file /etc/opt/rh/rh-php72/php-fpm.d/zabbix.conf, uncomment and set the right timezone for you.

`vim /etc/opt/rh/rh-php72/php-fpm.d/zabbix.conf`

`php_value[date.timezone] = America/Los_Angeles`

`systemctl restart zabbix-server zabbix-agent httpd rh-php72-php-fpm`

`systemctl enable zabbix-server zabbix-agent httpd rh-php72-php-fpm`

### Configure Zabbix frontend
**Step8:**
`http://server_ip_or_name/zabbix`

`Default Username = Admin Pass= zabbix `

### On the dashboard you will see the error message Zabbix server is not working
**Step9:**

`vim /etc/sysconfig/selinux`

`SELINUX=disable`

`restart the server init 6`


### Just to Next Next after putting your DB password and follow the following guide
**Step10:**

`https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-zabbix-to-securely-monitor-remote-servers-on-centos-7`



**Step13:**
**Step14:**
**Step15:**

# Install Zabbix Agent on Ubuntu 18.04
**Step11:**
`wget https://repo.zabbix.com/zabbix/5.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_5.0-1+focal_all.deb`

`sudo dpkg -i zabbix-release_5.0-1+focal_all.deb`

`sudo apt update`

`sudo apt install zabbix-agent`

**vim /etc/zabbix/zabbix_agentd.conf**

`Server=[zabbix server ip]`

`ServerActive=[zabbix server ip]`

`Hostname=[Hostname of client system ]`

sudo systemctl restart zabbix-agent

sudo systemctl enable zabbix-agent 

sudo systemctl stop zabbix-agent 

sudo systemctl status zabbix-agent

**Step12:**
# On Server Side

Please follow the following link 
`https://linoxide.com/install-zabbix-agent-on-ubuntu-20-04/`




## Reference 
**i took reference from the following website **

`https://www.howtoforge.com/tutorial/how-to-install-and-configure-zabbix-on-centos-7/`


`https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-zabbix-to-securely-monitor-remote-servers-on-centos-7`


`https://www.zabbix.com/download?zabbix=5.0&os_distribution=centos&os_version=7&db=mysql&ws=apache`


### Server Time Zone Sync

`timedatectl set-timezone America/Los_Angeles`

### Trouble Shoot

`service zabbix-server status`

`service zabbix-agent status`

`zabbix_server --version`

 

