```
apt update 
sudo vi /etc/network/interfaces
auto eth0
iface ens192 inet static
address 192.168.30.200    
netmask 255.255.255.0
gateway 192.168.30.254
dns-nameserver 8.8.8.8
systemctl restart networking.service
https://www.cnblogs.com/tianhei/p/7802064.html

https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions

sudo apt install python-pip
pip install docker-compose
```