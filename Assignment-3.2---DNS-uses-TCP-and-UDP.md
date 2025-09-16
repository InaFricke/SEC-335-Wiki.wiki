# Assignment 3.2 - DNS uses TCP and UDP


`sudo nmap -p 53 -sU -sS 10.0.5.22`

`-p 53` specifies the port number

`-sU` Flags for UDP

`-sS` Default TCP scan

Figure out how to run nmap against 10.0.5.22 in such a way that both tcp/53 and udp/53 are checked. Provide a screenshot of your command and output similar to the screenshot below.

<img width="615" height="241" alt="image" src="https://github.com/user-attachments/assets/01a71ce1-3631-4531-945e-197a79523abf" />

#### Wireshark

Using Wireshark, create a capture filter for port 53 in interface wg0 (remember this is not a display filter)

wg0 doesn't exist on my computer so I am using eth0

<img width="787" height="265" alt="image" src="https://github.com/user-attachments/assets/90979188-3426-431a-8f95-dedb18d7aaef" />

Run nslookup against 10.0.5.21 using the dns server 10.0.5.22.  Provide a screenshot showing the traffic similar to the one below that shows your nslookup command and an indication the protocol is UDP.

### Deliverable 1.  

It could not find 10.0.5.21 in the DNS lookup. I am still able to prove it is using UDP by the filter.

<img width="978" height="625" alt="image" src="https://github.com/user-attachments/assets/e3070486-b9c7-41e5-be26-1e2bfbe1e513" />

### Deliverable 2

Figure out how to coax nslookup to use tcp and repeat the lookup, continuing to capture packets to tcp/udp 53. Provide a screenshot similar to the one below that shows the modified nslookup command and the new packets. The illustration is also a reminder of why UDP is so efficient.

`sudo nslookup -vc 10.5.5.21 10.0.5.22`

`-vc` (old name for tcp)

This visual demonstrated that UDP is far more efficient than TCP

<img width="806" height="443" alt="image" src="https://github.com/user-attachments/assets/47a47a7a-2cd6-4618-be07-6e652958124e" />

### Deliverable 3. 

Change your capture so that you are monitoring eth0 using the same port 53 capture filter. That is what I have done for the last 2 because I do not have wg0.


Repeat the zone transfer from zonetransfer.me from Activity 3.1. Provide a screenshot showing the tcp stream of this transfer. (Yes, zone transfers use TCP)

Find the name servers:

`dig @8.8.8.8 +short NS zonetransfer.me `

<img width="399" height="93" alt="image" src="https://github.com/user-attachments/assets/1b072c3c-71e0-4483-a97a-267c6041d7a7" />

Run zone transfer:

`dig axfr @nsztm1.digi.ninja zonetransfers.me > zt.txt`

`dig axfr @nsztm2.digi.ninja zonetransfers.me >> zt.txt`


<img width="982" height="451" alt="image" src="https://github.com/user-attachments/assets/0398ade9-7b1a-4489-806d-efa5f3bf2336" />



