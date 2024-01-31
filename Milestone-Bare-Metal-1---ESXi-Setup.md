# Milestone 1

### Demonstration Video

https://drive.google.com/file/d/1bvkF1XwCBUbe6JoQJXWNTYbm0upDurgn/view?usp=sharing

## Setting up ESXi

- Access your server by navigating to its ip in your browser and login using the credentials that have been sent by Ryan

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/bc4253ce-d0da-41c1-8dcc-19a7505b32c2)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/2344391d-fa2b-4175-8143-81cca68a8cbe)

- Power on the machine

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/3ef28be4-1315-4d26-9149-1ae5c1e5c948)

- Remote control through iKVM/HTML5

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/71593483-5625-4de0-8ec7-6b8aad7a083c)

(we were given a flashdrive with ESXi already on it which was plugged into our server)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/79d6499f-ec21-4389-918d-abc605d9d74e)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/c592df6d-be02-44c8-9e8f-51dd890825ed)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/ac66eba3-c126-4af3-a1b3-b33e72d822ff)


Ensure that all network settings are properly set

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/7d481487-dc21-4e9e-affa-dbbec0678565)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/e44146d3-4fd3-4afd-a226-2cc23364344d)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/335f2163-ba2b-4e80-a21f-7c61cae9e249)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/a870116c-e2e1-4ce3-85e6-7bff02ee30ec)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/0d16b3a2-28bf-4be7-ba41-2d5ff3eb0244)


Enable SSH (in this screenshot it is already enabled so it says disable)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/53927c83-8131-486c-945e-4d94f64b8870)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/e8d656ba-98b4-4a83-ac7d-5f961f2fa2c7)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/bbb70b10-1cfe-4aa4-a96c-8b377bcb1897)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/63d7dddb-4df5-4550-9a61-5a7a5f3ea0ea)

## Setting up 480-FW machine

- Create a new VM using a pfsense ISO

- Use the settings shown below 
![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/80033291-f838-47f6-a1a2-5ed1600ba56c)

- Once configured start machine and go through initial set up and downloads

- Set up two interfaces, WAN and LAN as shown below

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/aa9fd5a6-51aa-493a-9dae-b8add1eb4fe3)

- **MAKE SURE YOU REMEMBERED TO SET UP THE CORRECT GATEWAY**

- This should now be properly configured

## Setting up 480-WAN Xubuntu machine

- Create a new machine in ESXi and use our xubuntu ISO to create it

- Configure it with the below settings
 
![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/f473ca20-f5e9-4a7b-900d-4ced16164e37)

- Install minimal version of xubuntu in initial install 

- Create a new user account that will be able to gain root access

- Use the script that we were given to install all necessary software using "wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-desktop.sh"

- Then restart the machine and ensure that you are on the correct network adapter (480-WAN)

- Configure networking for the machine

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/4f1dd499-cfe1-4db0-8650-7378eb282aa2)

## Deliverables

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/5e7bc4a6-c288-49d2-8ead-963380f97d9b)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/9f768d2a-dad3-4713-9394-07bad9e450fa)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/8b007c4c-3817-44c9-bfa4-9ae87a00e626)

