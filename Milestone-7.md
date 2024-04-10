## Demos

* Demo 1 7.1-2: https://drive.google.com/file/d/1FLiWwfpRJfRj83nZmcFI_VlSqf5-XB8F/view

* Demo 2 7.3: 

* Demo 3 7.4:

# 7.1 Rocky Setup

* Download minimal version of Rocky Linux 9

https://rockylinux.org/download/

* Go through initial config and set root login

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/b2db6364-1221-4fb1-a13d-4b2a5f48b472)
![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/1cad4692-b690-45cd-a726-df60eb7c8146)

## Sysprep Script

* Run sysprep script from devin (all of the lines below) then shutdown the VM and take a snapshot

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

# 7.2 DHCP Services on fw-blue1 and a static (or dynamic) route on 480-fw

## FW Config

* Open 480-fw (pfsense) web gui at 192.168.7.48 in the case of this lab

* Go to System then routing 

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/3418f1f7-cf15-4223-9f25-701f1142ff65)

* Now you should be on the gateways tab and click add, then set the configs shown below

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/03b8cd8d-4203-4cf1-95ee-82857cf642b9)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/5576e93e-5fbd-42ed-abea-4badd176d050)

* Now go to static routes and click add then use the configs below

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/6acc30cc-0820-4a20-a483-1f8539952c2f)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/60ff0df4-3b39-4975-a938-582dbb2c2d93)

## Ansible DHCP

* Inventory now in yaml format

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/122254ec-aa29-429b-8991-9e1cd1f98bd8)

* DHCP config playbook

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/236bb2fe-f746-4191-bf8e-dff433c312b5)

* Run playbook

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/d3e3a963-1f39-4b4e-a7ed-b203a38cc41e)

* Check to make sure it worked

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/61a94454-5a7f-444a-8308-6d7e8e0eb830)


## Cloning Rocky/DHCP

* Clone 3 Rocky VMs like so and then name them Rocky1,2,3

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/8b625c0b-4778-40a3-82c1-2709c580a4f6)

* Set them to the Blue1-LAN network then check IPs to make sure dhcp is working 

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/98e5f0a2-1c92-4249-9a3b-8cb459fce9c6)

# 7.3 Post Provisioning Rocky-1-3 with Ansible

* Linux Yaml:

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/b7af672e-5beb-4b39-89f7-a75fcb6a8e4c)

* Rocky Playbook

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/45001f86-e33b-4520-9bbc-1691cd973613)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/73ed34d2-c024-42bf-b132-fa755df6ba76)

## Ubuntu Ansible

* Create 2 Ubuntu clones like so:

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/43e16b6a-b635-47d8-8b68-3fac4f8e6ba6)



