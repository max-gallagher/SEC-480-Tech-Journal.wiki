## Documentation

### New-Network Function

```powershell
function New-Network { param([string] $VMHost)
    try {
    Write-Host "VMHost: $VMHost"
    Write-Host("Starting to create a New Network")
    $switchName = Read-Host("What would you like to name the new switch?") 
    $newSwitch = New-VirtualSwitch -VMHost $VMHost -Name $switchName 
    $pgName = Read-Host("What would you like to name your new portgroup?") 
    New-VirtualPortGroup -VirtualSwitch $newSwitch -Name $pgName 
    Write-Host("Switch Created") -ForegroundColor Green
    Get-VirtualSwitch
    }
    catch {
        Write-Host "Error: $_" -ForegroundColor Red
    }
```

### Get-IP function
```powershell
function Get-IP { param([string] $VMName)
    Write-Host("Here are is your information for that VM") -ForegroundColor Cyan
    $VM = Get-VM -Name $VMName
    $IPAddress = ($VM.Guest.IPAddress | Where-Object { $_ -match '\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}' })
    $NetAdapter = Get-NetworkAdapter -VM $VM
    $MACAddress = $NetAdapter.MacAddress
   
    Write-Host "VM Name: $VMName" -ForegroundColor Yellow
    Write-Host "MAC Address: $MACAddress" -ForegroundColor Yellow
    Write-Host "IP Address: $IPAddress" -ForegroundColor Yellow
   }
```

### Creating snapshot for blue1-fw

As someone who used pfsense for our initial firewall I hade to create a fresh vyos box in order to get a base vm for the blue1-fw. 

* A Vyos ISO can be found here [https://drive.google.com/file/d/1gLOgEhaoWv64UJgvsooCbhV1ffQ3kClS/view](https://drive.google.com/file/d/1gLOgEhaoWv64UJgvsooCbhV1ffQ3kClS/view)

* Make sure that you clear out the interfaces before you set the snapshot as there are some defaults that are in place

### Cloning for blue1-fw

The cloning was very easy, all you need to do is run the linked clone function that we created in the last module against the vyos snapshot and give it the correct name.

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/8271bdb6-260b-4cee-a8b6-ac8d9054e32c)

### PowerVM Function

```powershell
function PowerVM { param ([string] $VMNAME)
   $skipPower = Read-Host "Would you like to power on/off a VM? [y or n]"
   if ($skipPower -eq "Y" -or $skipPower -eq "y") 
   {
    $powerOpt = Read-Host "Would you like to turn the VM on or off?"
    if ($powerOpt -eq "on")
    {
        Start-VM $VMName
        Write-Host "$VMName has been started" -ForegroundColor Green
    }
    elseif ($powerOpt -eq "off") {
        Stop-VM $VMName
        Write-Host "$VMName has been stopped" -ForegroundColor Green
    }
    else {
        Write-Host ("invalid response, skipping power settings")
    } 
 }
    else {
        Write-Host ("Skipping VM Power Settings")
    }

 }
```

### Set-Network Function

```powershell
function Set-Network { param ([string] $VMName)
Get-NetworkAdapter $VMName
    $selectedAdapter=$null
        try {
            $adapters = Get-NetworkAdapter $VMName
            $index = 1
            Write-Host "Here are your available network adapters:" -ForegroundColor Cyan
            foreach($adapter in $adapters)
                {
                    Write-Host "[$index] $($adapter.Name)"
                    $index+=1
                }
                $pick_index = Read-Host "Which index number do you wish to pick?"
                $selectedAdapter = $adapters[$pick_index -1]
                Write-Host "You picked $($selectedAdapter.Name)"
                }
            catch {
                Write-Host "Invalid Adapter" -ForegroundColor "Red"
            }     
    $selectedVNetwork = $null
            try {
                $vNetworks = Get-VirtualNetwork
                $index = 1
                Write-Host "Here are your available virtual networks"
                foreach($vNetwork in $vNetworks)
                    {
                        Write-Host "[$index] $($vNetwork.Name)"
                        $index+=1
                    }
                    $pick_index = Read-Host "Which index number do you wish to pick?"
                    $selectedVNetwork = $vNetworks[$pick_index -1]
                    Write-Host "You picked $($selectedVNetwork.Name)"
                    Set-NetworkAdapter -NetworkAdapter $selectedAdapter -NetworkName $selectedVNetwork
                }
            catch {
                Write-Host "Invalid virtual network" -ForegroundColor "Red"
            }
            
    $changeAnother = Read-Host "Do you want to change another network adapter? (Y/N)"
        while ($changeAnother -eq 'Y') {
            try {
                $adapters = Get-NetworkAdapter $VMName
                $index = 1
                Write-Host "Here are your available network adapters:" -ForegroundColor Cyan
                foreach($adapter in $adapters)
                    {
                        Write-Host "[$index] $($adapter.Name)"
                        $index+=1
                    }
                    $pick_index = Read-Host "Which index number do you wish to pick?"
                    $selectedAdapter = $adapters[$pick_index -1]
                    Write-Host "You picked $($selectedAdapter.Name)"
                }
            catch {
                    Write-Host "Invalid Adapter" -ForegroundColor "Red"
                }    
            try {
                    $vNetworks = Get-VirtualNetwork
                    $index = 1
                    Write-Host "Here are your available virtual networks"
                    foreach($vNetwork in $vNetworks)
                    {
                        Write-Host "[$index] $($vNetwork.Name)"
                        $index+=1
                    }
                    $pick_index = Read-Host "Which index number do you wish to pick?"
                    $selectedVNetwork = $vNetworks[$pick_index -1]
                    Write-Host "You picked $($selectedVNetwork.Name)"
                    Set-NetworkAdapter -NetworkAdapter $selectedAdapter -NetworkName $selectedVNetwork
                }
            catch {
                    Write-Host "Invalid virtual network" -ForegroundColor "Red"
                }        
                $changeAnother = Read-Host "Do you want to change another network adapter? (Y/N)"
                }
  }
```

### Installing Ansible

Follow the instructions from [https://greenmountaincyber.com/docs/topics/vmware/powercli/xubuntu-dependencies](https://greenmountaincyber.com/docs/topics/vmware/powercli/xubuntu-dependencies)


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

### First ansible ping

* Within the 480 directory on my xubuntu box (the folder that contains all of our scripts) create a new directory named ansible and create a directory in that named vyos.

* Create a new file named "blue1-fw-vars.txt", obviously for other cases you are going to replace blue1-fw with the name of the box being used

* Fill that file with information as show below to create the vyos user in ansible

```
[vyos]
10.0.17.102 hostname=blue1-fw mac=00:50:56:91:69:e1 wan_ip=10.0.17.200 lan_ip=10.0.5.2 lan=10.0.5.0/24 nameserver=10.0.17.4 gateway=10.0.17.2

[vyos:vars]
ansible_python_interpreter=/usr/bin/python3
```

* Now you can run the ping with the line shown below

```
ansible vyos -m ping -i blue1-fw-vars.txt --user vyos --ask-pass
```

### Vyos Config

* Create 2 new files in the ansible/vyos directory name 1 config.boot.j2 and the other vyos-config.yml

* config.boot.j2 will contain the configurations you want for your vyos box except with the specifics of ips, mac address, hostnames, etc replaced with the variables set in the vyos user we have in the blue1-fw-vars.txt file

* vyos-config.yml will be our ansible config file and will be formatted as shown below

```ansible
- name: vyos network config
  hosts: vyos
  vars_prompt:

  - name: password
    prompt: Enter your new vyos password
    private: true
  tasks:
    - name: Set the password hash fact
      set_fact:
        password_hash: "{{ password | password_hash('sha512') }}"
    - name: load vyos config from template
      become: yes
      template:
        src: /home/max/480/ansible/vyos/config.boot.j2
        dest: /config/config.boot
        mode: "0775"
        owner: root
        group: vyattacfg
    - name: bounce and end
      become: yes
      shell: nohup bash -c "/usr/bin/sleep 10 && /usr/sbin/shutdown -r now" &
```

### Running the ansible playbook

* In a bash terminal run the script below
```
ansible-playbook -i blue1-fw-vars.txt --user vyos --ask-pass vyos-config.yml
```

## Deliverables

### 6.1: 
Deliverable 1: Video

https://drive.google.com/file/d/1d1Wdnl0YmB2bf_LFZJTaKW-_HdUYoA39/view

### 6.2:

Deliverable 2:

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/8271bdb6-260b-4cee-a8b6-ac8d9054e32c)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/0f0753bd-aa74-4bef-9d29-30fedb5edaed)

Deliverable 3:

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/09d747ca-5e31-441d-94d0-f7a49cac7225)

Deliverable 4: Video

https://drive.google.com/file/d/1JCQF5_A_96NQHL07GQSCpVNnuXL-pjDc/view

### 6.3:

Deliverable 5: First ansible ping

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/464a4c6f-898c-401e-b9ab-968975846c33)


### 6.4:

Deliverable 6: Ansible Video

https://drive.google.com/file/d/1Gm5cq1AP3i_NQ_-umMZ5Qtjf6Ne7fa64/view

## New-Network Function

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/0ea410b6-227e-438a-a007-a12fa9233321)


## Get-IP Function

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/25ad404b-bd59-40b1-8575-a5772888b8f5)


## Cloning Vyos Base image:

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/ca39711e-51d8-4257-b5db-3270873752cf)

## PowerVM Function

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/6b467f19-b0ef-4578-a83e-db256f1703df)

## Set-Network Function

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/09531c77-571f-4170-be0a-626373e8cdbb)


