# 7.1 Rocky Setup

https://rockylinux.org/download/

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/b2db6364-1221-4fb1-a13d-4b2a5f48b472)
![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/1cad4692-b690-45cd-a726-df60eb7c8146)

## Sysprep Script

* Run sysprep script (all of the lines below) then shutdown the VM and take a snapshot

```
 yum update -y
 yum install open-vm-tools -y
 echo > /etc/machine-id
```
```
 /usr/sbin/logrotate -f /etc/logrotate.conf
 /bin/rm -f /var/log/*-20* /var/log/*.gz
```
```
 /bin/cat /dev/null > /var/log/audit/audit.log
 /bin/cat /dev/null > /var/log/wtmp
```
```
/bin/rm -f /etc/udev/rules.d/70*
```
```
/bin/sed -i '/^\(HWADDR\|UUID\|IPADDR\|NETMASK\|GATEWAY\)=/d' /etc/sysconfig/network-scripts/ifcfg-e*
```
```
 /bin/rm -rf /tmp/*
 /bin/rm -rf /var/tmp/*
```
```
/bin/rm -f /etc/ssh/*key*
```
```
 /bin/rm -f /root/.bash_history
 unset HISTFILE
```
```
 /bin/sed -i "s/HOSTNAME=.*/HOSTNAME=localhost.localdomain/g" /etc/sysconfig/network
 /bin/hostnamectl set-hostname localhost.localdomain
```
```
 /bin/sed -i '/1.1.1.1.1/'d /etc/rsyslog.conf

 rm -v /root/.ssh/known_hosts

 yum clean all
```

#7.2 DHCP Services on fw-blue1 and a static (or dynamic) route on 480-fw

* Open 480-fw (pfsense) web gui at 192.168.7.48 in the case of this lab

* Go to System then routing 

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/3418f1f7-cf15-4223-9f25-701f1142ff65)

* Now you should be on the gateways tab and click add, then set the configs shown below

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/03b8cd8d-4203-4cf1-95ee-82857cf642b9)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/5576e93e-5fbd-42ed-abea-4badd176d050)

* Now go to static routes and click add then use the configs below

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/6acc30cc-0820-4a20-a483-1f8539952c2f)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/60ff0df4-3b39-4975-a938-582dbb2c2d93)


