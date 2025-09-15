# Assignment 3.1 - Powershell and DNS


We are asking the DNS Server on 192.168.4.4 to resolve the IP Address 192.168.3.100.  It turns out this is the instructor's PC in FOSTER 202.

Extend the one liner by creating a powershell script that takes a network prefix, the dns server to use (one of the cyber.local dns servers).

`Resolve-DnsName -DnsOnly 192.168.3.100 -Server 192.168.4.4 -ErrorAction Ignore`

<img width="621" height="63" alt="image" src="https://github.com/user-attachments/assets/104ad46e-022d-4c07-8dc1-efff8d4675b4" />


### Deliverable 1. 

Provide a screenshot similar to the one below showing the program run against the foster subnet. The simplistic run shown here, just increments the octet in the 192.168.3.0/24 from 1 to 254.