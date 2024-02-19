## 4.1

### Set up AD Certificate Authority via Powershell 


* Install the AD-Certificate and ADCS-Cert-Authority features

```
Get-WindowsFeature -Name AD-Certificate
Install-WindowsFeature ADCS-Cert-Authority -IncludeManagementTools
```

* Create your certificate using the line below
```
Install-AdcsCertificationAuthority -CAType EnterpriseRootCa -CACommonName max.local -Credential Get-Credential -CryptoProviderName "ECDSA_P256#Microsoft Software Key Storage Provider" -KeyLength 256 -HashAlgorithmName SHA256 -ValidityPeriod Years -ValidityPeriodUnits 3
```

* You should now be able to access ADCS through dc1

* You can verify that it is working by running `netstat -ano | findstr 636`

### Domain Join Vsphere

* Login to vsphere using the vsphere Administrator account

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/3283249a-99f7-4122-8c23-1e8a458667a8)

* Click on the drop down menu in the top left and go to the Administration tab

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/90da00b5-c38a-4477-8512-bdda81f695aa)

* Go to single sign on configuration and then click on active directory domain

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/ae30537d-d044-4b5b-b12f-ab5893217ca2)

* Click join AD and fill in your domain name and your personal admin account information then reboot vSphere by going to your vCenter Server Management tab and clicking on actions then reboot

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/0344b43b-8cca-40c7-b9f1-b0f151114416)

* On dc1 create a new OU named accounts and create a vcenterldap service account within that OU

* Also create a new group named vcenter-admin within that OU and add both your personal admin account and the new service account to it

* Now lets send our cert over to our xubuntu machine through openssl using this line of code `openssl s_client -connect dc1.max.local:636 -showcerts`

* Now it is time to finish setting up our SSO users, so go back into vsphere sso configuration and now click on Identity Sources

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/7cb1748e-cb87-470f-85ec-5a0dc54da1c8)

* Click add and then fill it out as shown below adding your certificate in the certificates section

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/e5189a9c-c643-42e8-b686-142f9b4f4502)

* Lastly go to the SSO users and groups section so that we can give our accounts vsphere admin access

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/5c5ba9ad-af2c-4839-8dd3-1c38df94b8f6)
 
* This is done by going to the admin group and the where it says add members adding the vcenter-admin group that we made in our AD

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/aa803e9e-4a4b-4ded-a930-4431becd6644)

* You should now be able to login to vsphere using "max-adm@max.local" (obviously this is different depending on the name of the user you set)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/f88830ad-2650-4758-8634-d130f2935026)



## 4.2

### Code to install Powercli and Ansible

```
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
```
```
cat >> ~/.ansible.cfg << EOF                                                               
[defaults]
host_key_checking = false
EOF
```
```
sudo snap install powershell --classic
pwsh
Write-Host $PSVersionTable
```
* Access powershell/powercli by running `pwsh`
 
![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/a16213fe-671e-4c6a-a83a-47a5d945d3c7)

* to make things easier I made a vcenter variable and used it alongside the `Connect-VIServer` command to connect to max.local's vcenter

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/249af79b-ef13-48f9-b1a0-f28d267aa60f)

* List vms with Get-VM

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/84e0ccb0-4369-4b93-961c-a14b538c527a)

* Creating a snapshot variable

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/aae78699-68dd-4218-9b5a-ed3c8add3094)

* Creating a datastore Variable

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/1306730b-5b43-4a37-92be-a39cbaffa4cc)

* Creating a linkedClone to the vm being set

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/c7dc90b7-caa1-44d3-9b9c-532d4c9aaaa4)

* Using the linked clone + all other previously set variables we create a linked VM which is used to create the New VM

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/73190941-199c-4b0f-a6e8-e79f6da73aa4)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/ed9a30f3-61af-44e5-8f65-a81b653a0a80)

* Showing that the new VM is there but so is the linked clone

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/f0afdfce-57d6-48d6-b2c4-ac565e6c833a)

* Deleting the linked clone

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/183d70a0-037d-4be8-857d-143d79a7e846)

* Running my new script to create a xubuntu base VM

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/3ce37ee5-d3b7-40d9-a52e-29b940640397)

* This is the script I made to create the clones, this can be found in the code section of this github

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/d5d67e62-4c41-4fc2-ba27-046547e403df)


## 4.3

Ubuntu ISO: https://mu.releases.ubuntu.com/22.04.1/

Green Mountain Ubuntu Tutorial: https://greenmountaincyber.com/docs/topics/vmware/base-vms/ubuntu-server/

* First I create a BASEVM and PROD folder in vcenter for organizational purposes, base is for all vm bases while prod is for vms being used 

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/103641c2-e186-4ece-8904-059b9014712a)

* Using the Green Mountain Ubuntu Tutorial above I created a new Ubuntu 22.04 VM with 2 cp cores, 2 gbs of ram, and 20gbs of storage

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/3d75c5d3-7251-415a-964a-73efaf2710e8)

### Ubuntu VM Config

* Leave everything as default except for root login and install SSH Server, every step is shown below in screenshots for clarity if any confusion arises

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/c0e67bea-190f-409d-95a5-28e6be0cafbb)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/8dfbd819-0890-43c1-9e79-3a1d54c19725)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/3c7a208b-c1b8-4d86-b3e8-7eec90ed505a)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/c6210ffd-9a19-4ec0-a77f-43171fd7ac2e)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/4d120191-91c3-4ca8-bcc1-0842838417f0)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/68ea1013-6ba9-4315-b312-e2acc4cc1d0d)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/412000b5-6fc8-4c18-905b-081baff9980c)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/063e272c-59e7-435f-b870-1f8f714646a4)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/73ef9b2f-3c78-40e3-b0f6-88120dc5b361)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/1e513b46-ab40-4630-a7bc-f2e94613c2ba)







