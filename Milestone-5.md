# Milestone 5 - 480-utils.psm1

In this milestone we are licensing VCenter, vSphere, and ESXI


## Licensing VCenter

1. Register VMware IT Academy Account

If you are enrolled in a class that needs VMware software, you would (should) have received a welcome email from "info@itacademy.brightspace.com". Click the link in that email and then register your VMware IT Academy account.

2. Requesting a License from VMware/D2l Brightspace Site 
Request a license from the VMware IT Academy Software Licensing Brightspace Site: https://itacademy.vmware.com/catalog?pagename=Software-Licenses-Repository

* In the case of this class we want vSphere 8.x Enterprise Plus and vSphere Standard Server 8.x

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/5516ecd4-081a-403c-bcc1-3df014bc3c80)
![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/8aea9868-4e85-4c05-92ab-4121caf6bad9)

* Open your vcenter admin dashboard and click on Licenses in the left drop down menu

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/65572c60-1b77-4f77-a1e7-b8e7df2dd8de)

* Click add and then put in your license number that should have been emailed to you

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/531f2b1e-fc38-49d0-9839-f03eaca8b699)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/2a2b78d9-6cc1-46f6-9c8d-6f1840ee4600)

* Click assets and go to Vcenter Server System and add the server license there and go to hosts and add your Enterprise license there

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/a3696ae5-bb44-4470-a045-47ec6162a94d)


## Installing VSCode

* Install the VSCode package from code.visualstudio.com

* Finish the installation using apt install on the downloaded package

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/e583052c-0311-4f25-81b9-95500784f962)

* To install the powershell extension open VSCode and go to extensions, then search powershell and install the extension

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/909b39e8-da03-4a85-86d5-12487e1675c9)

## Create a Powershell Module

* Create necessary directories

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/a5aae7fd-19a3-4a2c-90cc-6ff3968f94ec)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/1acdadaf-0766-4269-aff3-3f1ac31075fd)

* Open VsCode and create files named 480-utils.psm1, 480driver.ps1, and 480.json

* 480-utils is where all of your functions will be stored and most of the coding will be done

* 480driver is used to run all of the functions

* 480.json stores commonly used variables

## 480 Util Functions

_The current goal for this module is to be able to gather vm information and create clones_

* **Banner function**

```
function 480Banner()
{
    Write-Host 
    "
    ░▒▓██████████████▓▒░ ░▒▓██████▓▒░░▒▓█▓▒░░▒▓█▓▒░      ░▒▓█▓▒░░▒▓█▓▒░▒▓████████▓▒░▒▓█▓▒░▒▓█▓▒░        
    ░▒▓█▓▒░░▒▓█▓▒░░▒▓█▓▒░▒▓█▓▒░░▒▓█▓▒░▒▓█▓▒░░▒▓█▓▒░      ░▒▓█▓▒░░▒▓█▓▒░  ░▒▓█▓▒░   ░▒▓█▓▒░▒▓█▓▒░        
    ░▒▓█▓▒░░▒▓█▓▒░░▒▓█▓▒░▒▓█▓▒░░▒▓█▓▒░▒▓█▓▒░░▒▓█▓▒░      ░▒▓█▓▒░░▒▓█▓▒░  ░▒▓█▓▒░   ░▒▓█▓▒░▒▓█▓▒░        
    ░▒▓█▓▒░░▒▓█▓▒░░▒▓█▓▒░▒▓████████▓▒░░▒▓██████▓▒░       ░▒▓█▓▒░░▒▓█▓▒░  ░▒▓█▓▒░   ░▒▓█▓▒░▒▓█▓▒░        
    ░▒▓█▓▒░░▒▓█▓▒░░▒▓█▓▒░▒▓█▓▒░░▒▓█▓▒░▒▓█▓▒░░▒▓█▓▒░      ░▒▓█▓▒░░▒▓█▓▒░  ░▒▓█▓▒░   ░▒▓█▓▒░▒▓█▓▒░        
    ░▒▓█▓▒░░▒▓█▓▒░░▒▓█▓▒░▒▓█▓▒░░▒▓█▓▒░▒▓█▓▒░░▒▓█▓▒░      ░▒▓█▓▒░░▒▓█▓▒░  ░▒▓█▓▒░   ░▒▓█▓▒░▒▓█▓▒░        
    ░▒▓█▓▒░░▒▓█▓▒░░▒▓█▓▒░▒▓█▓▒░░▒▓█▓▒░▒▓█▓▒░░▒▓█▓▒░       ░▒▓██████▓▒░   ░▒▓█▓▒░   ░▒▓█▓▒░▒▓████████▓▒░ 
                                                                         
     "
}
```

* **Connection function (this is how you connect to the vcenter)**
```
function 480Connect([string] $server)
{
    $conn = $global:DefaultVIServer
    #are we already connected>
    if ($conn){
        $msg = "Already Connected to: {0}" -f $conn

        Write-Host -ForegroundColor Green $msg
    }else {
        $conn = Connect-VIServer -server $server
        #If this fails, let Connect-VIServer handle the exception
    }
}
```

* **480 Disconnect function**
```

function 480Disconnect {
    $conn = $global:DefaultVIServer
    if ($conn) {
        Disconnect-VIServer -Server $conn -Confirm:$false
        Write-Host "Disconnected from $($conn.Name)" -ForegroundColor Green
} else {
    Write-Host "You are currently not connected to any servers." -ForegroundColor "Yellow"
}
}
```

* **Get config function**
```
function Get-480Config ([string] $config_path)
{
    Write-Host "Reading " $config_path
    $conf=$null
    if(Test-Path $config_path)
    {
        $conf = (Get-Content -Raw -Path $config_path | ConvertFrom-Json)
        $msg = "Using Configuration at {0}" -f $config_path
        Write-Host -ForegroundColor "Green" $msg
    }else {
        Write-Host -ForegroundColor "Yellow" "No Configuration"
    }
    return $conf
}    
```

* **Select VM Function (this function will be used as a general guideline for the next few functions and it shows how we are using indexes to allow the selection of different settings)**

```
function Select-VM([string] $folder)
{
    $selected_vm=$null
    try {
        $vms = Get-VM -Location $folder
        $index = 1
        Write-Host "Here are the vms in $folder :" -ForegroundColor Cyan
        foreach($vm in $vms)
        {
            Write-Host [$index] $vm.name
            $index+=1
        }
        $pick_index = Read-Host "Which index number [x] do you wish to pick?"
        $selected_vm = $vms[$pick_index -1]
        Write-Host "You picked" $selected_vm.name
        return $selected_vm
    }
    catch {
        Write-Host "Invalid Folder $folder" -ForegroundColor "Red"
    }    
}
```

* **Select Snapshot function**
```
function select_snapshot([string] $vm)
{  
    $selected_ss=$null
    try {
        $snapshots = Get-Snapshot -vm $vm
        $index = 1
        Write-Host "Here are the snapshots for $vm :" -ForegroundColor Cyan
        foreach($snapshot in $snapshots)
        {
            Write-Host [$index] $snapshot.name
            $index+=1
        }
        $pick_index = Read-Host "Which index number [x] do you wish to pick?"
        $selected_ss = $snapshots[$pick_index -1]
        Write-Host "You picked" $selected_ss.name
        return $selected_ss
    }
    catch {
        Write-Host "Invalid snapshot" -ForegroundColor "Red"
    }    
}
```

* **Select datastore function**
```
function select_datastore()
{

    $selected_ds=$null
    try {
        $datastores = Get-Datastore 
        $index = 1
        Write-Host "Here are your available datastores:" -ForegroundColor Cyan
        foreach($datastore in $datastores)
        {
            Write-Host [$index] $datastore.name
            $index+=1
        }
        $pick_index = Read-Host "Which index number [x] do you wish to pick?"
        $selected_ds = $datastores[$pick_index -1]
        Write-Host "You picked" $selected_ds.name
        return $selected_ds
        }
        catch {
            Write-Host "Invalid datastore $ds" -ForegroundColor "Red"
        }    
}
```

* **Select host function (this is the last selection function :D)**
```
function select_host ()
{
    $selected_host=$null
    try {
        $hosts = Get-VMHost
        $index = 1
        Write-Host "Here are your available hosts:" -ForegroundColor Cyan
        foreach($vmhost in $hosts)
        {
            Write-Host [$index] $vmhost.name
            $index+=1
        }
        $pick_index = Read-Host "Which index number [x] do you wish to pick?"
        $selected_host = $hosts[$pick_index -1]
        Write-Host "You picked" $selected_host.name
        return $selected_host
        }
        catch {
            Write-Host "Invalid host $vmhost" -ForegroundColor "Red"
        }    
}
```

* **Function to create our linked clone/new vm**

  * This function makes use of way more parameters than the rest as it needs to use everything we have gotten so far

  * The Write-Hosts at the begging are just used to ensure that everything has been properly detected, mainly used for testing but kept as a safety measure

  * The rest makes use of parts of our cloner script from the last module to create the linked clone, make a vm from it, then delete the clone

```
function New-LinkedClone {param([string] $VMName,[string] $SnapshotName,[string] $Datastore,[string] $VMHost)
    
    Write-Host "VMName: $VMName"
    Write-Host "SnapshotName: $SnapshotName"
    Write-Host "Datastore: $Datastore"
    Write-Host "VMHost: $VMHost"

    $NewVMName = Read-Host "What would you like to name the VM: "
    $linkedClone = "{0}.linked" -f $VMName
    try {
        $linkedVM = New-VM -LinkedClone -Name $linkedClone -VM $VMName -ReferenceSnapshot $SnapshotName -VMHost $VMHost -Datastore $Datastore
        $newVM = New-VM -Name $NewVMName -VM $linkedVM -VMHost $VMHost -Datastore $Datastore
        Write-Host "Linked clone and new VM created successfully." -ForegroundColor Green
        }
        catch {
            Write-Host "Error: $_" -ForegroundColor Red
        }
        if ($linkedVM) {
            $linkedVM | Remove-VM -Confirm:$false
            Write-Host "Linked clone removed." -ForegroundColor Green
        }
}
```