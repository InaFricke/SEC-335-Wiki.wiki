# Assignment 3.1 - Powershell and DNS


We are asking the DNS Server on 192.168.4.4 to resolve the IP Address 192.168.3.100.  It turns out this is the instructor's PC in FOSTER 202.

Extend the one liner by creating a powershell script that takes a network prefix, the dns server to use (one of the cyber.local dns servers).

`Resolve-DnsName -DnsOnly 192.168.3.100 -Server 192.168.4.4 -ErrorAction Ignore`

<img width="621" height="63" alt="image" src="https://github.com/user-attachments/assets/104ad46e-022d-4c07-8dc1-efff8d4675b4" />

The line above did not work. 


<img width="955" height="119" alt="image" src="https://github.com/user-attachments/assets/0ce93e07-b1dc-41c7-8a86-d043e3e1ebed" />

` Resolve-DnsName -Name 192.168.3.236 -Server 192.168.4.5 -DnsOnly -ErrorAction Ignore`


# Setup

1. `New-Item dns-resolver.ps1`

2. `Invoke-Item "dns-resolver.ps1`

3. `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`

<img width="529" height="119" alt="image" src="https://github.com/user-attachments/assets/23dcbe41-fcc5-4f22-b89c-ddfd672a3f9f" />

4. `.\dns-resolver.ps1 192.168.3 192.168.4.5`

<img width="435" height="51" alt="image" src="https://github.com/user-attachments/assets/021e01f5-07a4-42b9-8f75-85b29fa76fc2" />



### Deliverable 1. 

Provide a screenshot similar to the one below showing the program run against the foster subnet. The simplistic run shown here, just increments the octet in the 192.168.3.0/24 from 1 to 254.

<img width="450" height="52" alt="image" src="https://github.com/user-attachments/assets/ad80f6d1-ac51-46ac-bf42-373661699792" />

### Deliverable 2.

