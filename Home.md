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

we need to create a new database for our Zabbix installation. We will create a new database and user named 'zabbix' with password '1234'


**Step7:**
**Step8:**
**Step9:**
**Step10:**
**Step11:**
**Step12:**
**Step13:**
**Step14:**
**Step15:**





 

