# Class Activity 3.1 - DNS Enumeration

## DNS Enumeration Using Bash

DNS can be a treasure trove of information for penetration testers.  Hostnames, naming conventions, hierarchical namespaces and of course IP resolution can focus your attack efforts.  A misconfigured DNS server can also provide a great deal of information.

In lab 2.1 we used a technique to port scan using bash.  With a partner, revise your code to repeat this scan against 10.0.5.0/24, targeting the TCP port associated with DNS.  Pass a network prefix like (10.0.5) and a port (53) and scan from .1 through .254 on the network for DNS.

<img width="356" height="323" alt="image" src="https://github.com/user-attachments/assets/3271f309-97e4-4379-8657-f199012b7e12" />



### Deliverable 2

Provide a screenshot similar to the one below that shows your directory structure and the source code of your /24 port scanner.

<img width="719" height="719" alt="image" src="https://github.com/user-attachments/assets/247cbf81-cb1d-46f6-b058-8b394d670f27" />

***

## Set up github

```

git config --global user.name "InaFricke"
git config --global user.email "ina.fricke@mymail.champlain.edu"
git branch -M main
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/InaFricke/SEC-335-Wiki.git
git config --global credential.helper store
git push -u origin main --force

```
<img width="452" height="186" alt="image" src="https://github.com/user-attachments/assets/15e92c3e-7f47-4eef-bf80-43f92ea76b80" />


***

## DNS Reverse Lookup

Go ahead and ignore 10.0.5.2 (the firewall if it shows up in your scan) and settle in on the one other DNS server (10.0.5.22) that you've found.  We are going to attempt a zone transfer. This won't work because it is a secured DNS server.

<img width="440" height="136" alt="image" src="https://github.com/user-attachments/assets/b0a31fd9-7628-4d8e-948d-979dd5e7d8fb" />


Now, let's try a reverse lookup.  Take a look at the following nslookup command.  We can force nslookup to use a specific dns server (2) to lookup a host (1)

<img width="435" height="86" alt="image" src="https://github.com/user-attachments/assets/c61afb12-56c6-42b5-b4e5-9debef1491cd" />

`nslookup 10.0.5.21 10.0.5.22 `   

22 Is the DNS server

21 is the target IP
                                 
### Deliverable 3

<img width="407" height="318" alt="image" src="https://github.com/user-attachments/assets/32b3bb0e-5656-4ec4-90e8-af80387c6f8d" />

### Deliverable 4 

Provide a screenshot similar to the one below that shows your directory structure and the source code of your dns resolver.

<img width="853" height="553" alt="image" src="https://github.com/user-attachments/assets/66c703cd-b30d-49b5-8b7a-b9debf201c2f" />

## Using NMAP

Use nmap to find your DNS servers.  Figure out how to:

*   skip host discovery
*   use a grepable output to send results to dns-servers2.txt
*   only scan for a single tcp port across 10.0.5.0/24
*   only report "open" ports

- Pn (skips host discovery)

- p (port)

-- open (reports only open ports)

-oG (outputs a grepable format)

/24 scans the whole subnet

`sudo nmap -Pn -p 53 --open -oG dns-servers2.txt 10.0.5.0/24`

### Deliverable 5

<img width="620" height="224" alt="image" src="https://github.com/user-attachments/assets/5d9eb27f-2234-4339-8b71-35c969c2350f" />

## Reverse Lookup with NMAP

### Deliverable 6

The following nmap command will use -sL (list targets) while specifying a dns server. See if you can do some magic with grep and cut or awk to produce output similar to the one below. Provide a screenshot showing your modified nmap run. Note, you may have different hosts listed as our target environment changes and grows over time.

`sudo nmap -sL --dns-servers 10.0.5.22 10.0.5.0/24 | grep "(" | awk '{gsub(/[()]/,"",); print  "("  ")"}'`

<img width="811" height="366" alt="image" src="https://github.com/user-attachments/assets/ceb2fd1a-cad2-4662-b156-2e68428d1ea6" />

### Zone Transfer

Refer to the following site:  [https://digi.ninja/projects/zonetransferme.phpLinks to an external site.](https://digi.ninja/projects/zonetransferme.php). 

This security researcher has kindly set up a weak dns server that allows zone transfer.  We will use the following commands to see what a successful zone transfer looks like.

Find the name servers:

`dig @8.8.8.8 +short NS zonetransfer.me `

<img width="399" height="93" alt="image" src="https://github.com/user-attachments/assets/1b072c3c-71e0-4483-a97a-267c6041d7a7" />

Run zone transfer:

`dig axfr @nsztm1.digi.ninja zonetransfers.me > zt.txt`
`dig axfr @nsztm2.digi.ninja zonetransfers.me >> zt.txt`

Some parsing of zt.txt:

`cat zt.txt | awk {'print "\t\t\t"'} | grep -v ";" `

<img width="791" height="312" alt="image" src="https://github.com/user-attachments/assets/ac0615c0-a508-41c4-8460-3e73046db858" />


It worked yesterday and will not work today.

<img width="673" height="245" alt="image" src="https://github.com/user-attachments/assets/89525188-752d-4572-809b-b59965cbb85b" />


### Deliverable 7


zt.txt should have some useful information, see what you can do to parse it in a manner that we have a hostname and associated ip address.

`cat zt.txt | grep -v "^;" | grep "\sA\s" | awk '{print "\t\t\t"}' | grep -v ";"`

### Deliverable 8

[DNS enumeration](https://github.com/InaFricke/SEC-335-Wiki/wiki/DNS-enumeration)

### Deliverable 9
[Week 3 code](https://github.com/InaFricke/SEC-335-Wiki/tree/main/week3)






