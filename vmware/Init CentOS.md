### 1. Set hostname
```
hostnamectl set-hostname centos9-1
```

### 2. Set static IP address
Centos9 ens file had change to `/etc/NetworkManager/system-connections`
![first](../images/ipaddr/iparr_path.png)

1. ipv4 method `auto` is refer to dhcp proto. IPv4 address will change each time reboot.

2. ipv4 method `manual` refer to static IPv4 address.

3. address1 refer to static IP address, net mask, gateway.

4. dns Domain Name System, distributed directory service.

![first](../images/ipaddr/ip_config.png)

### 3. Update `/etc/hosts` file
```
vi /etc/hosts
```
![first](../images/ipaddr/hosts.png)

MacOS command:
```
sudo vi /etc/hosts

172.16.253.128  centos9-1
172.16.253.129  centos9-2
172.16.253.130  centos9-3
```

### 4. reboot
```
reboot
```

### 5. Install openssh-server
```
yum install openssh-server -y
```

### 6. Generate ssh key
```
ssh-keygen -t rsa
```
Then press `Enter` three times.

### 7. Create directory to store data for three VM
```
mkdir -p /export/data
mkdir -p /export/servers
mkdir -p /export/softeare
```

### 8. Copy ssh public key
```
ssh-copy-id centos9-1
```

### 9. Copy files stored ssh pubilc key to other VM
```
scp /root/.ssh/authorized_keys centos9-2:/root/.ssh
scp /root/.ssh/authorized_keys centos9-3:/root/.ssh
```

### 10. Uninstall java
Check java version
```
java -version
```

Search java files
```
rpm -qa | grep jdk
```

Remove the java files above in all VM
```
rpm -e --nodeps java-17-openjdk-headless-17.0.11.0.9-2.el9.aarch64
rpm -e --nodeps java-17-openjdk-17.0.11.0.9-2.el9.aarch64
rpm -e --nodeps java-17-openjdk-devel-17.0.11.0.9-2.el9.aarch64
```

### 11. Install java1.8
Make sure download right version of java
```
cat /proc/version
uname -m
```

Download java8 in Incognito/Private Mode Browsing: `Command+Shift+N` at 
`https://www.oracle.com/cn/java/technologies/downloads/#java8` account: `dqlovemj@gmail.com / Mr.DQ@2025`

Upload java package to `/export/softeare`

Installl jdk in one VM
```
tar -zxvf jdk-8u431-linux-aarch64.tar.gz -C /export/servers
cd /export/servers
mv jdk1.8.0_431 jdk1.8

vi /etc/profile

export JAVA_HOME=/export/servers/jdk1.8
export PATH=$PATH:$JAVA_HOME/bin
export CLASSPATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar

source /etc/profile

java -version

chmod -R +x /export/servers/jdk1.8/bin/java
```

Copy jdk to centos9-2 and centos9-3 
```
cd /export/servers
scp -r /export/servers/jdk1.8 centos9-2:$PWD
scp -r /export/servers/jdk1.8 centos9-3:$PWD
(failed!)

scp /etc/profile root@centos9-2:/etc/profile
scp /etc/profile root@centos9-3:/etc/profile
```

Enable jdk in centos9-2 and centos9-3
```
source /etc/profile
java -version
```

