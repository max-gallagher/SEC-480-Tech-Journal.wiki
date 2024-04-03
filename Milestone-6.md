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

## Installing Ansible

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
