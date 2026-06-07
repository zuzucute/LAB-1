<img width="942" height="266" alt="Screenshot 2026-06-07 144526" src="https://github.com/user-attachments/assets/3980bd35-31ad-4186-a40b-33f62f7f8454" /># LAB-1

Target Machine : Metasploitable 2
Target IP : 192.168.100.138
Attacker Machine : Kali Linux
Attacker IP : 192.168.100.131

step 1

I scan the target ip using nmap

```
nmap -sC -sV -Pn -vv 192.169.100.138
```
Output : 

<img width="952" height="841" alt="Screenshot 2026-06-07 144433" src="https://github.com/user-attachments/assets/509ed26d-b68e-48db-9a2f-4a44cf193b7a" />
<img width="941" height="827" alt="Screenshot 2026-06-07 144447" src="https://github.com/user-attachments/assets/0d289e13-5ad1-4453-b975-7dbcaff2bdd6" />
<img width="942" height="825" alt="Screenshot 2026-06-07 144500" src="https://github.com/user-attachments/assets/84830a1f-d2f2-4db6-b4d3-80dc0af5bb42" />
<img width="947" height="825" alt="Screenshot 2026-06-07 144514" src="https://github.com/user-attachments/assets/b5702333-af89-42f9-99ec-ca58d781f71b" />
<img width="942" height="266" alt="Screenshot 2026-06-07 144526" src="https://github.com/user-attachments/assets/ba278fd3-08c5-41cf-8a9c-a20b987c15c1" />

Finding open port : 

* 21/tcp - ftp
* 22/tcp - ssh
* 23/tcp - telnet
* 25/tcp - smtp
* 53/tcp - domain
* 80/tcp - http
* 111/tcp - rpcbind
* 139/tcp - netbios-ssn
* 445/tcp - netbios-ssn
* 512/tcp - exec
* 513/tcp - login
* 514/tcp - tcpwrapped
* 1099/tcp - java-rmi
* 1524/tcp - bindshell
* 2049/tcp - nfs
* 2121/tcp - ftp
* 3306/tcp - mysql
* 5432/tcp - postgresql
* 5900/tcp - vnc
* 6000/tcp - X11
* 6667/tcp - irc
* 8009/tcp - ajp13
* 8180/tcp - http



