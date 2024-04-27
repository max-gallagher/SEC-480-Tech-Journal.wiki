# 480 Milestone 9 - Blue1.local

## Demos/Deliverables:

9.1 Demo: https://drive.google.com/file/d/1fpIqxUPJsd70I4RU-Em3ux886gfkeRyd/view

## 9.1 Server Core Linked Clone

Goals: 

- Use 480Utils to spin up a new  2019-server (Linked Clone from your 2019 Server Base) which will be a Domain Controller for the BLUE network (dc-blue1)

- Create a new 480Utils Function to set a static IP configuration on the new Windows VM (dc-blue1)


### Create Blue DC

* Clone our 2019 server base and name it dc-blue1 and put it on the blue-lan network

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/03835cd5-a881-4190-ae28-96363da9b066)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/8299ea34-e5ec-47a5-9f1d-c2028d04fc06)

### Create function to set static ip of a windows box

```powershell
# Define the Set-WindowsIP function
function Set-WindowsIP {
    param (
        [Parameter(Mandatory=$true)]
        [string]$VM,

        [Parameter(Mandatory=$true)]
        [string]$GuestUser,

        [Parameter(Mandatory=$true)]
        [SecureString]$GuestPassword,

        [Parameter(Mandatory=$true)]
        [string]$ScriptType,

        [Parameter(Mandatory=$true)]
        [string]$IPAddress,

        [Parameter(Mandatory=$true)]
        [string]$SubnetMask,

        [Parameter(Mandatory=$true)]
        [string]$Gateway,

        [Parameter(Mandatory=$true)]
        [string]$NameServer
    )
    
    # netsh command
    $NetshCommand = "netsh interface ip set address name='Ethernet0' static $IPAddress $SubnetMask $Gateway"

    # Execute the script using Invoke-VMScript
    Invoke-VMScript -VM $VM -ScriptText $NetshCommand -GuestUser $GuestUser -GuestPassword $GuestPassword 
}
```

## 9.2 ADDS Deployment

Goals

Create an Ansible Playbook to do the following on dc-blue1 to do the following

- Set the local admin password

- Set the hostname (followed by reboot)

- Create a New Forest/Domain called something like BLUE.local (reboot)

- Create OU structure in AD

### Playbook

```

```

### Inventory File

```

```
