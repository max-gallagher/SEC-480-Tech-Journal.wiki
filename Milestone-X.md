# Milestone X - FOG

## Deliverables
Deliverable 1. Navigate to fog.yourname.local and show the fog dashboard with green circles indicating that fog and its storage services are up and running (see video 5.1).

Deliverable 2. Show evidence of your xubuntu capture within fog's image management screen similar to this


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
```

* install git and then clone the fog project
```
git clone https://github.com/FOGProject/fogproject.git
```

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/7e9f4aa9-1fba-4e9a-9b85-149eb94cda3a)

* from the fogproject/bin directory run installfog.sh

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/5e4556c6-56b5-4fd8-98b9-b0fbe974f8c0)

* Now go forward with the installation

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/3379d52a-f60c-4fbd-993e-45d599cea713)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/92c3260b-f255-41d9-9ce7-5d9e53699b41)

* Open in browser to finish installation at https://10.0.17.106/fog/managment

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/abe2eb4b-94b1-46d7-8333-98fb16ba6b50)

* Now go back to the Fog box and click enter to continue

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/67a08c4d-a8d6-4ff0-8207-36f699fb5150)

* Login to the web gui and change password

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/b2416e88-63c1-4c68-ac3b-8297341892ed)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/caac4439-d613-4e4c-8e29-125fbba2a4d7)

## 5.2 Image Capture Tasks


