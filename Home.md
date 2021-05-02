# Welcome to the zabbix wiki!

### Install Apache2/httpd on CentOS 7

**Step1:** sudo yum -y install httpd

**Step2:** systemctl start httpd     and   systemctl enable httpd  and systemctl status httpd

### Make HTTP port 80 in the LISTEN state.

**Step3:** netstat -plntu   
 
           firewall-cmd --add-service={http,https} --permanent

           firewall-cmd --reload

**Step4:**


 

