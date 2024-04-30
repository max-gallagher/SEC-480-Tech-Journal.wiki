# Milestone X - FOG


## Set-up:

* Download a minimal Rocky 8 ISO, it can be found here:
 https://docs.google.com/document/d/1oOHN57oZhDUsSdeHNok-zl89F_toi-P4muklXPrFbvU/edit#heading=h.d1w4faomwvfj

* Using that ISO configure a new VM with it, ensure you add a second hard disk as it is required for this lab

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/c5742f97-e677-4696-b25a-dfbfef636b8c)

* Go through basic Rocky installation:

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/de635e5b-04a0-4715-9591-35a761666035)

* Install OpenSSH server and disable IPv6

``` 
sudo dnf install -y openssh-server 
```
```
sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.lo.disable_ipv6=1
```
* Run prep script:

https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-server.sh

* Powerdown and take snapshot

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/d999bc09-0013-46c1-8cfb-4c91cd2363b6)

* Create a clone using powercli script of this snapshot

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/485ee8c2-d083-4563-a198-742c4933008d)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/b1705fd4-2e5a-4ba3-b4cb-139367c8433b)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/be0a78fe-a5d0-4f02-ba9b-403da2cb06bd)


## Fog Install

* Set hostname to fog (this happened when I made the clone and set the name)

* Create a sudo user named fog

* Create PTR record

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/be0a78fe-a5d0-4f02-ba9b-403da2cb06bd)

* Configure second disk

```
fdisk /dev/sdb
n #new partition
p #primary
#Everything else is default
w #write disk
```
![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/f1fad650-cda7-4e78-b0a0-b6103ae7cdb9)

* Create a filesystem for the partition using mkfs
```
mkfs.ext4 /dev/sdb1
```
* Mount the partition
```
mkdir images #make mount directory
nano /etc/fstab # Make the changes shown below on the last line
```
![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/c02ddd25-9e35-40e5-aad9-1229a5374244)

```
mount -a
