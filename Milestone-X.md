Milestone X - FOG


Set-up:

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