# Milestone X - FOG

## Deliverables
Deliverable 1. Navigate to fog.yourname.local and show the fog dashboard with green circles indicating that fog and its storage services are up and running (see video 5.1).

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/382f6a1d-2286-4cbe-90b4-e54165dccea2)

https://drive.google.com/file/d/1CGQVac-R2j6bRmwzmbYr8qz812YMqIWW/view

Deliverable 2. Show evidence of your xubuntu capture within fog's image management screen similar to this

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/66be0cf1-549d-4134-8069-c024e02461da)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/fde237fb-efcb-464f-8b66-c1200e1c6292)

Deliverable 3.  Show evidence of your xubuntu deploy by either capturing a video or screenshot of the Partclone deployment process similar to the one in Video 5.2

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/3b2f23a7-8961-4b5b-9385-604598cd8dd4)


Deliverable 4.  Pick any OS, Xubuntu is fine, and go through the base vm creation, fog capture and deploy process.  For Windows 10, you will need to sysprep an image just as you did for server 2019.  This is something we will need to do for future milestones anyway.



Deliverable 5.  At the end of your video demonstration, capture a structured walk through of all the wiki content you generated in support of this milestone (this is instead of a link)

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

* Apply DHCP scope options 66 and 67

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/fa3645f7-15ca-4e30-9396-109177c404f4)

* Create a xubuntu linked clone for capture
![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/ecf3cfd1-1b5a-485c-b933-2f948b16a6c5)

* Create a new image in fog

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/27e5ef06-f1e9-42b7-9d0f-89dc49686e9f)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/7f390dbb-6329-4bed-9b17-228481f54c35)

* Register as a capture target
  * Power on target vm
![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/cc1106bc-e585-4235-83b9-fcff7b5f32a3)

* Save and begin boot
![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/051ab5ba-21c9-47ec-8a02-047936324de7)

* Wait until it looks like it is starting back up then shutdown

* Check fog hosts and it should be there

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/146ee73c-966a-4b9d-afef-d6b6808cd613)

* click yellow arrow under tasks to create a capture task

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/18474ad0-45c0-4f3d-a95c-3d928cab715b)

* go to tasks, click list all hosts and click yellow button again

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/d8ef6f73-6321-439b-bc21-ae770159cbfb)

* turn on xubuntu capture and boot to bios again

* It will start cloning to FOG

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/4cd1dc6c-08d0-489e-8d9b-dfdc885449af)

* Power off capture target

* Check images in Fog to check if the image was properly captured
![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/63646097-e952-46a7-b677-4d59eb75287f)

## Deploy image

* Create a new vm named xubuntu-deploy
![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/2d05251e-c7f0-4169-a428-0aaaf1972f4c)

* Power VM and boot to network

* Scroll to deploy image
![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/6826512c-9bb7-452c-a8f7-071b95c4cba0)

* login

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/d703dc59-8db9-4c24-8586-b2c9e8339378)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/11d949b8-e003-4cd5-8d8f-1414714d9730)

* Then the part clone should begin

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/f51c99ab-9288-4d95-b8da-6e93098b06fd)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/b9a621aa-732d-4bfb-bcd6-81d5a6941262)


