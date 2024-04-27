# 480 Milestone 9 - Blue1.local

## Demos/Deliverables:

9.1 Demo: https://drive.google.com/file/d/1fpIqxUPJsd70I4RU-Em3ux886gfkeRyd/view

9.2 Demo: https://drive.google.com/file/d/1t3fgIu5CUTXtnIzsP9vz7tu576Q17s80/view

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
# ansible-playbook -i windows.yaml windows-playbook.yml --ask-pass

- name: Windows setup
  hosts: 10.0.5.5
  vars_prompt:
  - name: username
    prompt: Enter user
    private: false
  - name: password
    prompt: Enter password
  - name: domain
    prompt: Enter domain
    private: false
  - name: hostname
    prompt: Set hostname
    private: false

  vars: 
    ansible_shell_type: powershell
  tasks:
  - name: ADDS Setup
    ansible.windows.win_powershell: 
      script: |
        Rename-Computer -NewName "{{ hostname }}"

  - name: Forest Setup 
    ansible.windows.win_domain: 
      dns_domain_name: "{{ domain }}"
      safe_mode_password: "{{ password }}"
    register: domain_install

  - name: Reboot
    win_reboot:
      reboot_timeout: 600
    when: domain_install.reboot_required

  - name: Add domain admin to group
    win_domain_group_membership:
      name: "Domain Admins"
      members:
        - ["{{ username }}"]
      state: present

  - name: OU 
    ansible.windows.win_powershell:
      script: |
        Add-OU -Identity "blue1" -Members deployer
        New-ADOrganizationalUnit -Name "BLUE1" -Path "DC=BLUE1,DC=LOCAL"
        New-ADOrganizationalUnit -Name "Accounts" -Path "OU=BLUE1,DC=BLUE1,DC=LOCAL"
        New-ADOrganizationalUnit -Name "Groups" -Path "OU=Accounts,OU=BLUE1,DC=BLUE,DC=LOCAL"
        New-ADOrganizationalUnit -Name "Computers" -Path "OU=BLUE1,DC=BLUE1,DC=LOCAL"
        New-ADOrganizationalUnit -Name "Servers" -Path "OU=Computers,OU=BLUE1,DC=BLUE1,DC=LOCAL"
        New-ADOrganizationalUnit -Name "Workstations" -Path "OU=Computers,OU=BLUE1,DC=BLUE1,DC=LOCAL"
```

### Inventory File

```
windows:
  hosts:
  children:    
    ubuntu:
      hosts:
        10.0.5.5:
      vars:
        device: eth0

  vars:
    ansible_user: deployer
    prefix: 24
    gateway: 10.0.5.2
    name_server: 10.0.5.5
    domain: blue1.local
    ansible_shell_type: powershell
```
