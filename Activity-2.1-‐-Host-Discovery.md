# Activity 2.1 - Host Discovery

Create new user with root privleges on on Kali

Name: ina PW: Roxi

`su ina`

### Deliverable 1 Ping on Wireshark

1. Start capture

2. Ping 10.0.5.21

3. Filter for `ICMP` or `ip.addr == 10.0.5.21`

<img width="1112" height="445" alt="{9D779364-93E9-46CD-8DBC-3A7C4C8A8949}" src="https://github.com/user-attachments/assets/02a0c9ec-434b-4ba4-a366-f326082cc115" />

### Deliverable 2

1. cd /home/SEC335

2. nano IP.bash

3. chmod +x upIps.sh

<img width="428" height="500" alt="image" src="https://github.com/user-attachments/assets/2fefdbd8-da45-406f-a6af-4cbb891b8538" />

4. 

<img width="638" height="274" alt="image" src="https://github.com/user-attachments/assets/f53aafef-8f36-410d-9850-c1dd2e148a19" />

### Deliverable 3 Fping

1. 
<img width="510" height="632" alt="image" src="https://github.com/user-attachments/assets/b9372ede-8195-4bbb-ba74-40d98a74a046" />

2. 
<img width="597" height="252" alt="image" src="https://github.com/user-attachments/assets/9705ca26-6786-4f5c-8f1f-6c325311d376" />

### Nmap

https://nmap.org/book/man-host-discovery.html

Nmap is an open-source security tool for network discovery and auditing, used to scan networks for hosts, identify open ports, detect services and their versions, and find security vulnerabilities. 

`-sn` 

(No port scan) This option tells Nmap not to do a port scan after host discovery, and only print out the available hosts that responded to the host discovery probes. This is often known as a “ping scan”, but you can also request that traceroute and NSE host scripts be run.


### Deliverable 4

1. start a wireshark capture

2. open terminal 

3. run `sudo nmap -sn 10.0.5.21`

4. 
<img width="1956" height="598" alt="image" src="https://github.com/user-attachments/assets/b9ca6e5f-2a46-4e99-a404-751a63e84c4c" />

### Deliverable 5

Closely examine What destination ports and protocols were used in the use case?  What observations do you have when comparing this to the ping and fping tests?

TCP and ICMP were used. Ports 80, 443 and the source port was 33098.

### Deliverable 6 

1. 
<img width="446" height="332" alt="image" src="https://github.com/user-attachments/assets/be5a2767-767b-4a77-8f53-23399aeda074" />

2. 
<img width="444" height="305" alt="image" src="https://github.com/user-attachments/assets/01e5a6bb-4577-4927-b3d9-45eead2c6989" />



