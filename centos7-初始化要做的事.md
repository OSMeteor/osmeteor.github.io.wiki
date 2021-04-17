- 设置静态ip

```
vi /etc/resolv.conf 
nameserver 8.8.8.8 
nameserver 8.8.4.4

cd /etc/sysconfig/network-scripts/
修改 vi ifcfg-ens192 
BOOTPROTO=static 
ONBOOT=yes
IPADDR=
NETMASK=255.255.255.0
GATEWAY=
DNS1=8.8.8.8
DNS2=8.8.4.4
service network restart    #重启网络
停止防火墙 
systemctl stop firewalld.service #停止firewall
systemctl disable firewalld.service #禁止firewall开机启动

安装docker  https://blog.csdn.net/bbwangj/article/details/76040122?utm_source=debugrun&utm_medium=referral
安装docker-compose  https://docs.docker.com/compose/install/

sudo curl -L "https://github.com/docker/compose/releases/download/1.27.3/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
国内 curl -L https://get.daocloud.io/docker/compose/releases/download/1.25.0/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose

sudo chmod +x /usr/local/bin/docker-compose
systemctl start docker 
systemctl enable docker
yum install wget -y
yum install vim -y 

```

```
 ps  -ef | grep nginx
```
