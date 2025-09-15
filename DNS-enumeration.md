# DNS Enumeration

The process of DNS enumeration involves discovering and accounting for all possible DNS records of a domain name. This includes:

* Hostnames
* DNS record names
* DNS record types
* TTLs
* IP addresses

[Recorded Future](https://www.recordedfuture.com/threat-intelligence-101/tools-and-techniques/dns-enumeration)

DNS is an Internet service that translates domain names into IP addresses. Each time you use a domain name, DNS translates the name into the corresponding IP address. In order to do the translation DNS holds [records](http://www.iana.org/assignments/dns-parameters) for each domain. The most important are the A, CNAME, and MX records. The A record stores the host IP address. The CNAME is an alias record, which is used to give multiple aliases to a single computer. The MX record is the mail exchange record, which tells mail servers how to route email for this domain.


## Dig

Dig queries DNS servers directly. Dig comes standard with all the major Linux distributions, and is useful for verifying and troubleshooting DNS problems.

`dig www.hungrypenguin.net`

`+short` (drastically cuts the output of the command)

`MX` (or another record type will call those specific records only)

[Linux.com](https://www.linux.com/training-tutorials/check-your-dns-records-dig/)


## Reverse DNS lookups 

are utilized to:

* Discover the domain names associated with IP addresses, aiding in mapping the infrastructure of a target domain

* Uncover hostnames that are not easily discoverable through standard DNS enumeration techniques

* Gain insight into an organization’s internal naming schemes and server roles by analyzing naming conventions used in reverse DNS records.

A reverse IP lookup can help identify A records corresponding to an IP address, indicating possible virtual hosts on a web server and potential security weaknesses. 


## Zone Transfer Exploitation

The function of zone transfer in DNS is designed to duplicate DNS records across servers. However, if misconfigured, it can be exploited to leak a complete copy of the zone file, revealing all the DNS names and IP addresses hosted by the primary server. Attackers exploit DNS zone transfer vulnerabilities using tools like ‘dig’, ‘nslookup’, and specialized tools like DNSrecon and Fierce, to perform AXFR and IXFR queries, potentially obtaining sensitive DNS data including all domain records and recent changes made to them.



