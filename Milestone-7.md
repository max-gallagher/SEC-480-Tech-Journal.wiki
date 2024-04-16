## Demos

### Part 1

* Demo 1 7.1-2: https://drive.google.com/file/d/1FLiWwfpRJfRj83nZmcFI_VlSqf5-XB8F/view

### Part 2

* Demo 2 7.3 (Rocky Playbook): https://drive.google.com/file/d/1GaHchw7AWxHode1cEAt2gv9QpycGnfns/view

* Demo 3 7.4 (Ubuntu Playbook) : https://drive.google.com/file/d/1O9PIRh61Y0b5WHYwZO7daaN5VAHLHYqX/view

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

```
linux:
  hosts:
  children:
    rocky:
      hosts:
        10.0.5.75: 
          hostname: rocky-1
          lan_ip: 10.0.5.10 
        10.0.5.76:
          hostname: rocky-2
          lan_ip: 10.0.5.11
        10.0.5.77:
          hostname: rocky-3
          lan_ip: 10.0.5.12
      vars:
        device: "{{ ansible_default_ipv4.interface }}"

  vars:
    public_key: "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQDEQnBb6S04hvX/p95itQPKncSXX7LSITpaz0bhY4n8N086Nwpft4pjxhOqb2RbTTYoqfpX7abT9kvobe+9ruC8K/AdctwFcgGoe1xy0cI4z57O9/ogauZxGfIssKKr7lF+XLwP6JaYDkB21BGXK1KKfaS2JMuNXwHvaxK2qcdhn7d2FECncck2AQWYCpnoFl/J3QRuYeKZePPlDa0tDUoAmNQX1ekhp1Kn5mgaodhcxZKFIC7aX0U8842GikbKXNHxrlqkEVggIM31/wWF/4fF2/LX3OlrxzsH4FrmZW0l6dR1KVKtNuZbHquQncrQWarr3cM0H/qpfTRzca3qdIHq8ZaMUwFM6dbb+Svs1N6TbczD5A3/qrHLxX8rSJp51PSs6NqWQuFq9zZzjNxac/Pxth/jbWeJP3qVrFckbqZhtC0X39YkYzgHLMre+PlBF9kL/3eLcV8tpzX+z+ZMaofNp8xb1kXG69LPBNsFAtx49MNWs4O7hDRCqpJhzZ6qmos= max@xubuntu-wan"
    ansible_user: root
    prefix: 24
    gateway: 10.0.5.2
    name_server: 10.0.5.5
    domain: blue1.local
```

* Rocky Playbook:
```
#this playbook performs post provisioning configuration of rocky
#ansible-playbook -i linux.yaml --ask-pass ./rocky-playbook.yml
- name: rocky config
  hosts: rocky
  tasks:
  - name: create the .ssh directory if it is not there
    file:
      path: "/home/{{ ansible_user }}/.ssh"
      state: directory
      mode: 0700
  - name: create authorized_kes file
    file:
      path: "/home/{{ ansible_user }}/.ssh/authorized_keys"
      state: touch
      mode: 0644
  - name: copy over key block and append to authorized_keys
    blockinfile:
      dest: "/home/{{ ansible_user }}/.ssh/authorized_keys"
      block: "{{ public_key }}"
  
  - name: create sudoers dropin file for 480
    file:
      path: /etc/sudoers.d/480
      state: touch
      mode: 0400
    become: yes
  
  - name: create a drop in entry in /etc/sudoers.d/480
    blockinfile:
      dest: /etc/sudoers.d/480
      block: "{{ ansible_user }}  ALL=(ALL) NOPASSWD: ALL"
    become: yes
  
  - name: set hostname
    hostname:
      name: "{{ hostname }}"
    become: yes

  - name: add host to hosts file
    lineinfile:
      path: /etc/hosts
      line: "127.0.1.1  {{ hostname }}"
    become: yes

  - name: run nmcli
#nmcli connection modify ens192 ipv4.address 10.0.5.10/24 ipv4.gateway 10.0.5.2 ipv4.dns '10.0.5.5 10.0.5.2' ipv4.method manual
    nmcli:
      conn_name: "{{ device }}"
      ip4: "{{ lan_ip }}/24"
      gw4: "{{ gateway }}"
      state: present
      type: ethernet
      dns4:
        - "{{ name_server }}"
        - "{{ gateway }}"
      method4: manual
    become: yes

  - name: bounce the box
    shell: "sleep 5 && shutdown -r"
    become: yes
    async: 1
    poll: 0
```

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/45001f86-e33b-4520-9bbc-1691cd973613)

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/73ed34d2-c024-42bf-b132-fa755df6ba76)

* Run with the line below:
```
ansible-playbook -i linux.yaml --ask-pass ./rocky-playbook.yml
```

## Ubuntu Ansible

### Cloning Ubuntu

* Create 2 Ubuntu clones like so:

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/43e16b6a-b635-47d8-8b68-3fac4f8e6ba6)

* Set them to Blue network and then check their ips

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/85d536f3-7e77-41e5-a3f5-c74d4d9c56ea)

### Ubuntu Playbook/Inventory

* Now it is time to get back to ansible, in the lab we are told the easiest way to do this is through netplan configuration

* Update linux.yaml to contain an ubuntu profile

```
linux:
  hosts:
  children:
    rocky:
      hosts:
        10.0.5.75: 
          hostname: rocky-1
          lan_ip: 10.0.5.10 
        10.0.5.76:
          hostname: rocky-2
          lan_ip: 10.0.5.11
        10.0.5.77:
          hostname: rocky-3
          lan_ip: 10.0.5.12
      vars:
        device: "{{ ansible_default_ipv4.interface }}"
    ubuntu:
      hosts:
        10.0.5.78:
          hostname: ubuntu-1
          lan_ip: 10.0.5.30
        10.0.5.79:
          hostname: ubuntu-2
          lan_ip: 10.0.5.31

  vars:
    public_key: "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQDEQnBb6S04hvX/p95itQPKncSXX7LSITpaz0bhY4n8N086Nwpft4pjxhOqb2RbTTYoqfpX7abT9kvobe+9ruC8K/AdctwFcgGoe1xy0cI4z57O9/ogauZxGfIssKKr7lF+XLwP6JaYDkB21BGXK1KKfaS2JMuNXwHvaxK2qcdhn7d2FECncck2AQWYCpnoFl/J3QRuYeKZePPlDa0tDUoAmNQX1ekhp1Kn5mgaodhcxZKFIC7aX0U8842GikbKXNHxrlqkEVggIM31/wWF/4fF2/LX3OlrxzsH4FrmZW0l6dR1KVKtNuZbHquQncrQWarr3cM0H/qpfTRzca3qdIHq8ZaMUwFM6dbb+Svs1N6TbczD5A3/qrHLxX8rSJp51PSs6NqWQuFq9zZzjNxac/Pxth/jbWeJP3qVrFckbqZhtC0X39YkYzgHLMre+PlBF9kL/3eLcV8tpzX+z+ZMaofNp8xb1kXG69LPBNsFAtx49MNWs4O7hDRCqpJhzZ6qmos= max@xubuntu-wan"
    ansible_user: root
    prefix: 24
    gateway: 10.0.5.2
    name_server: 10.0.5.5
    domain: blue1.local
```

![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/21031429-609f-4efc-93e6-ade38674d633)

* Create a new file named ubuntu-playbook.yml, we are going to be using our rocky playbook as a base for this and make ubuntu specific changes

* In this case the ubuntu specific changes are sending over a netplan file that we are going to make then applying it.

```
  - name: Netplan
    template:
      src: /home/max/480/ansible/Rocky/00-installer-config.yaml.j2
      dest: /etc/netplan/01-netcfg.yaml
      mode: "0644"
      owner: root
      group: root
    become: yes

  - name: Apply Netplan
    shell: "sudo netplan apply | reboot"
    become: yes
    async: 1
    poll: 0
```

* Time to create the netplan file:

```
network:
  ethernets:
    ens34:
      addresses:
        - {{ lan_ip }}/24
      nameservers:
        addresses:
        - {{ name_server }}
        - {{ gateway }}
      routes:
        - to: default
          via: {{ gateway }}
  version: 2
  renderer: networkd
```

* Use the line below to run the playbook **MAKE SURE TO USE -K THIS IS NEEDED** 
```
ansible-playbook -i linux.yaml --ask-pass ./ubuntu-playbook.yml -K
```