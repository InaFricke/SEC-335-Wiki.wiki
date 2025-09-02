# Kali Linux Penetration Testing Bible by Gus Khawaja

Book link: https://ez01.skillport.com/skillportfe/assetSummaryPage.action?assetid=RW$113382:_ss_book:158026#summary/BOOKS/RW$113382:_ss_book:158026

## Chapter 3: network host and scanning

This is the first step in the penetration testing workflow

#### The basics of networking

- TCP (handshake)
<img width="780" height="344" alt="image" src="https://github.com/user-attachments/assets/cae2dc16-0e91-46c3-8247-18eaf6ccd978" />

- UDP (audio and video streaming

- ICMP (testing connectivity)

- ARP Address resolution protocol maps IPV four addresses to Mac addresses this is essential for an internal network (arp -a)

- Port numbers and IP addresses are like brothers and sisters a port number is like a Civic address the streets name the IP address is not enough to get to a certain place you need the Civic number a.k.a. the port number

#### OSI layers

<img width="780" height="344" alt="image" src="https://github.com/user-attachments/assets/49c68c5a-969a-4bb0-9daf-c54e51867217" />

#### network scanning

Identifying live hosts

* Ping `ping X.x.x.x`- quickly check the network connection

* ARP  `arp -scan` (on kali) - utility that maps IP addresses into physical MAC addresses in a local network.

##### Nmap

* Nmap `$nmap -sn [IP Address / Range]` - sent an ICP echo request ICP timestamp request ACK packet to port 80 in packet to port 443 and an ARP request

* TCP Port SYN Scan ` $nmap -sS [IP address / Range]`- SYN Scan

* UDP `$nmap -sU [IP Address / Range]` `$nmap -sU -T5 [IP Address / Range]` 

If you're targeting a specific port, then use the -p option, followed by the port number, range, or list:

To scan for the HTTP port 80 on the network
`$nmap -p 80 [IP Address / Range]`

if you want to include all the ports, then use the -p- 

The option for doing a version scan in Nmap is -sV.

You can change the end map version intensity

add the -O option to detect the operating system of the target host

NSE - Nmap has a scripting engine that contains additional functionalities (use category scans or arguments)

### DNS enumeration 

allows you to identify the nature of the target host you want to scan and use public search engines to search for hidden domain names

- DNS Brute-Force

- DNS ZOne transfer

- DNS subdomain tools


## Chapter 4


## Passive Recon