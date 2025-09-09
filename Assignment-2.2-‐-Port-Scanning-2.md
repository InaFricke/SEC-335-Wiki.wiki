# Lab 2.2 - Port Scanning 2

* turn on windows machine

* get IP on SEC335WAN  SEC335-WAN in the same range (10.0.17.0/24) 

* add new admin account

* dissable or delete champuser


***

IP: 10.0.17.130 

Default GW: 10.0.17.2

***

`net user /add [username] [password]` (create user)

`net localgroup administrators [username] /add` (add to admin group)

`net user ina` (check)

`net user [username] /delete` (delete champuser)

***

### ICMP and Windows 10

#### Deliverable 1 
1. windows IP: 10.0.17.130 

2. Ping windows from kali (should fail)
<img width="461" height="196" alt="{3D9183B3-81A3-4C69-984A-67F7A44C33C7}" src="https://github.com/user-attachments/assets/6666b284-def1-4db6-9f2d-6e85a1584f80" />

3. Ping Kali IP: 10.0.17.106 from Windows 10 (it should work)
<img width="428" height="189" alt="{CC1E300F-6B43-4500-8B97-FFC98895FD61}" src="https://github.com/user-attachments/assets/d6344655-8030-4fdc-bb9f-4083e06e2840" />

4. Wireshark on eth0 (not wg0) using a capture filter for your windows host ip address

Run these wile capturing on Kali
`ping 10.0.17.130 -c 1`
`sudo nmap 10.0.17.130 -p 9999`

<img width="468" height="389" alt="{ADB581AF-3FE9-4F10-90E0-538A22571126}" src="https://github.com/user-attachments/assets/0687c304-69d1-4693-b013-88cb213b1cbf" />

<img width="961" height="226" alt="{7666EA32-3F7F-44E2-A358-1BEF2C143B4F}" src="https://github.com/user-attachments/assets/65bf8312-4d6a-4064-920c-919553199619" />

ARP

<img width="985" height="254" alt="{D5CA6286-B027-45E9-90C1-F217C9B81A47}" src="https://github.com/user-attachments/assets/c37b0890-7bee-456e-a555-adf23bf8dbf2" />


#### Deliverable 2

`sudo nmap -p 3389 10.0.17.130`

Conduct an nmap scan against the rdp tcp port from your kali system. RDP is 3389.

<img width="477" height="240" alt="{3D94CA3D-2226-4195-9844-C000EC17DBC2}" src="https://github.com/user-attachments/assets/77f53683-4cfe-4550-9d03-34d0d7ef67cc" />

#### Deliverable 3

1. enable rdp on windows 

<img width="414" height="251" alt="{223F4B89-953E-4CE5-9B64-49FE4F253DB0}" src="https://github.com/user-attachments/assets/8bb342dd-d5e6-4df6-bdcd-21750fee2b54" />

2. On Kali, make sure xfreerdp is installed and figure out how to initiate an RDP session to your windows box.  Provide a screenshot similar to the one below.

`sudo apt-get install freerdp3-x11`

3. `sudo xfreerdp3 /v:10.0.17.130 /u:Ina /p:Roxi`

<img width="709" height="382" alt="{0A3340AB-2AC2-4B9C-BD9E-0C6CCA755210}" src="https://github.com/user-attachments/assets/91f5740d-9227-43c6-b792-b8fae62e3829" />

#### Deliverable 4

You will note a bit more verbiage than seen without the flag.

`sudo nmap -sV -p 3389 10.0.17.130`

<img width="625" height="240" alt="{D7C4A54D-73B9-4329-BD83-A0232E37250F}" src="https://github.com/user-attachments/assets/6d96d145-7815-4cc4-8a1c-3aae1217e8e4" />

### OS Detection, Version Detection, Script Scanning and traceroute

#### Deliverable 5

Replace -sV with -A to attempt to derive more information on the host and exposed service.  Provide a screenshot similar to the one below.  You will notice that the rdp-ntlm-info script provides a good deal of information (1) and that the OS detection output is not very accurate at all.

`sudo nmap -A -p 3389 10.0.17.130`

<img width="669" height="642" alt="{0E8BB3C3-DA3F-4778-B3DF-922A0106E25E}" src="https://github.com/user-attachments/assets/4a614603-7603-4461-9216-04dbc2efff18" />

#### Deliverable 6.  Run an nmap scan against your windows 10 system.  Only target tcp ports 1-6000.  Provide a screenshot showing your command and output.

`sudo nmap -p 1-6000 10.0.17.130`

<img width="555" height="204" alt="{17A94873-943A-4AD3-9A5A-099749385259}" src="https://github.com/user-attachments/assets/6c9653f6-ec8d-4e40-b3e7-9676e4b642d3" />

### More open ports

Turn on file and print sharing

<img width="723" height="554" alt="{C926B0FB-A9A5-4DA1-A245-D0244EE537D4}" src="https://github.com/user-attachments/assets/289d3408-4dd3-4d86-b7f9-3e1971318a0b" />


#### Deliverable 7

`sudo nmap -p 1-6000 10.0.17.130`

135/tcp
139/tcp
445/tcp
3389/tcp

<img width="542" height="233" alt="{F319B008-5C1A-4C04-8226-BC0DF1D28E4F}" src="https://github.com/user-attachments/assets/9a11749d-5882-4f36-9397-975ce968e060" />

#### Deliverable 8

Run a version scan against only the ports exposed above. I am not sure why these are giving different results.

`sudo nmap -sV -p 135,139,445,3389 10.0.17.130`

<img width="774" height="263" alt="{9156A5CD-63B1-4A68-8684-D82EA66FF2C8}" src="https://github.com/user-attachments/assets/26bc8f72-b5c3-4ec2-9813-80e4ef2f4562" />

#### Deliverable 9 

`sudo nmap -A -o -sV -sC --traceroute -p 135,139,445,3389 10.0.17.130`

<img width="836" height="775" alt="{D5F068B4-035B-4C5E-AA74-65852771B284}" src="https://github.com/user-attachments/assets/4ed1d4fa-0a2e-4d0c-abb3-d87dc91b20f2" />


#### Deliverable 10

Nmap: https://github.com/InaFricke/SEC-335-Wiki/wiki/Nmap

#### Deliverable 11

Reflections are inline my journal.

