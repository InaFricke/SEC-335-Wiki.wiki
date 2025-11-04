

































Nmap 
- sudo nmap -A -p (port num) (ip)
Replace -sV with -A to attempt to derive more information on the host and exposed service. Provide a screenshot similar to the one below. You will notice that the rdp-ntlm-info script provides a good deal of information (1) and that the OS detection output is not very accurate at all.

TheHarvester



Use **theHarvester** of Kali, gather as much info as you can about your organization using passive techniques (no DNS options): You can use theHarvester where -d defines you domain and -b defines the source. You can try the options:



### Nmap 
$nmap -sn [IP Address / Range] - sent an ICP echo request ICP timestamp request ACK packet to port 80 in packet to port 443 and an ARP request

TCP Port SYN Scan  $nmap -sS [IP address / Range]- SYN Scan

UDP $nmap -sU [IP Address / Range] $nmap -sU -T5 [IP Address / Range]

If you're targeting a specific port, then use the -p option, followed by the port number, range, or list:

To scan for the HTTP port 80 on the network $nmap -p 80 [IP Address / Range]

if you want to include all the ports, then use the -p-

The option for doing a version scan in Nmap is -sV.

You can change the end map version intensity

add the -O option to detect the operating system of the target host

NSE - Nmap has a scripting engine that contains additional functionalities (use category scans or arguments)

### The Harvester

$theHarvester -d [domain] -b [online sources] -s

theHarvester -d ethicalhackingblog.com -b all -s

d is for specifying your target's name. (If you use the [ethicalhackingblog.com](http://ethicalhackingblog.com/) domain name like shown in the figure, don't be surprised if you find no results because the domain is secured for such attacks.)

-s is to search on the Shodan web engine.

-b is the online data source name;

### DiMitry

dmitry -wnse [domain-name.com]

-w: Perform a Whois lookup.

-n: Retrieve records from [Netcraft.com](http://netcraft.com/) about the target.

-s: Look for subdomains.

-e: Search for e-mail addresses.

-p: Scan for TCP open port (this is not passive).

