### Class Activity 3.1 - DNS Enumeration

### Deliverable 1

In lab 2.1 we used a technique to port scan using bash.  With a partner, revise your code to repeat this scan against 10.0.5.0/24, targeting the TCP port associated with DNS.  Pass a network prefix like (10.0.5) and a port (53) and scan from .1 through .254 on the network for DNS.

<img width="356" height="323" alt="image" src="https://github.com/user-attachments/assets/3271f309-97e4-4379-8657-f199012b7e12" />



### Deliverable 2

Provide a screenshot similar to the one below that shows your directory structure and the source code of your /24 port scanner.

<img width="719" height="719" alt="image" src="https://github.com/user-attachments/assets/247cbf81-cb1d-46f6-b058-8b394d670f27" />

##### DNS Reverse Lookup

Go ahead and ignore 10.0.5.2 (the firewall if it shows up in your scan) and settle in on the one other DNS server (10.0.5.22) that you've found.  We are going to attempt a zone transfer. This won't work because it is a secured DNS server.

<img width="440" height="136" alt="image" src="https://github.com/user-attachments/assets/b0a31fd9-7628-4d8e-948d-979dd5e7d8fb" />


Now, let's try a reverse lookup.  Take a look at the following nslookup command.  We can force nslookup to use a specific dns server (2) to lookup a host (1)

<img width="435" height="86" alt="image" src="https://github.com/user-attachments/assets/c61afb12-56c6-42b5-b4e5-9debef1491cd" />

`nslookup 10.0.5.21 10.0.5.22 `   

22 Is the DNS server

21 is the target IP
                                 
### Deliverable 3

<img width="407" height="318" alt="image" src="https://github.com/user-attachments/assets/32b3bb0e-5656-4ec4-90e8-af80387c6f8d" />

