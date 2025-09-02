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

* If you're targeting a specific port, then use the -p option, followed by the port number, range, or list:

* To scan for the HTTP port 80 on the network
`$nmap -p 80 [IP Address / Range]`

* if you want to include all the ports, then use the -p- 

* The option for doing a version scan in Nmap is -sV.

* You can change the end map version intensity

* add the -O option to detect the operating system of the target host

* NSE - Nmap has a scripting engine that contains additional functionalities (use category scans or arguments)

### DNS enumeration 

allows you to identify the nature of the target host you want to scan and use public search engines to search for hidden domain names

- DNS Brute-Force - A technique that systematically tests common subdomain names against a target domain to discover hidden or unlisted subdomains that may not be publicly documented.

- DNS ZOne transfer - An attack method that attempts to retrieve a complete copy of a DNS zone file from a misconfigured DNS server, potentially exposing all subdomains and internal network information at once.

- DNS subdomain tools - Automated utilities and scripts that combine multiple discovery methods (dictionary attacks, certificate transparency logs, search engines, etc.) to efficiently enumerate subdomains of a target domain. exp Fierce


## Chapter 4: Internet information gathering

#### Passive Footprinting and Reconnaissance - Collecting data about your target using publicly available sources.

It is important to know what you are looking for

* * 1. Company subdomains

* * 1. Websites

* * 1. Public IP addresses (including the one on the cloud AWS/Azure)

* *  Leaked internal IP addresses

* *  Public DNS records (MX mail records, etc.)

* *  Leaked credentials (mainly on GitHub or Pastebin)

* *  Previous breaches

* *  Significant business change (e.g., acquisitions)

* *  Business financial information (this can reveal a secret partner)

* *  Business phone numbers (for social engineering)

* *  Employee public information (for social engineering)

### search engines

1. Google search engine: [google.com](http://google.com/)

Google gives you the ability to query their database, this can be called Google Dorking

2. Shodan online scanner: shodan.io

3. DuckDuckGo search engine: [duckduckgo.com](http://duckduckgo.com/)

4. Kali Linux has many tools pre-installed that can be used for passive information gathering

5. Whois database

* Registrant name

* Contact phone number

* E-mail address

* Entity physical address

* Domain expiry date

* NS (Name Servers) servers

6. The Harvester is used to figure out email addresses

`$theHarvester -d [domain] -b [online sources] -s`

`theHarvester -d ethicalhackingblog.com -b all -s`

d is for specifying your target's name. (If you use the [ethicalhackingblog.com](http://ethicalhackingblog.com/) domain name like shown in the figure, don't be surprised if you find no results because the domain is secured for such attacks.)

-s is to search on the Shodan web engine.

-b is the online data source name;

7. DMitry - DMitry

`dmitry -wnse [domain-name.com]`

-w: Perform a Whois lookup.

-n: Retrieve records from [Netcraft.com](http://netcraft.com/) about the target.

-s: Look for subdomains.

-e: Search for e-mail addresses.

-p: Scan for TCP open port (this is not passive).

8. Maltego
