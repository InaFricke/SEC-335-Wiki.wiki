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
