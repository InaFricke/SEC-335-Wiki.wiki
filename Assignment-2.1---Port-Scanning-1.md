# Assignment 2.1 - Port Scanning 1

### With bash - single host single port

1. Open up wireshark with a display filter on tcp port 80

2. Execute the echo shown in 2

`bash -c "echo >/dev/tcp/10.0.5.21/80"`

3. Capture the TCP handshake, push and then tear down as shown in 3

#### Deliverable 1

<img width="925" height="321" alt="image" src="https://github.com/user-attachments/assets/85a59a1a-54d4-4013-a538-c647de7142aa" />

Flags used in setup and teardown of TCP:
1. FIN
2. ACK
3. RST

### With bash - single host single port


Create a short  list of popular tcp ports (exhaustive scans do take time)
Recreate the script shown in 3.  Collaborate with your teammates and add enhancements such as error checking, parameter and option checking and output enhancement (in its current state it provides csv output).  Make sure to give credits in your code with a few comments.

1. Move sweep.txt to week2 `cp ../week1/sweep.txt sweep.txt`

2. Manually create a short  list of popular tcp ports (exhaustive scans do take time)


Working script without additional security and redundency checks

`sudo bash portscanner.bash sweep.txt mytcpports.txt`

<img width="653" height="341" alt="image" src="https://github.com/user-attachments/assets/42097bc0-acc6-49c6-82a1-bd70c1826fca" />


```sh
#!/bin/bash

hostfile=$1
portfile=$2
echo "Host, Port"
for host in $(cat "${hostfile}"); do
        for port in $(cat "${portfile}"); do
                timeout .1  bash -c "echo >/dev/tcp/$host/$port" 2>/>
                echo "$host,$port"
        done
done 
``

3. Add this section at the top of the script. I am improving the script by adding input validation to check that exactly 2 arguments (hostfile and portfile) are provided when the script is called.

```sh
if [ $# -ne 2 ]; then
    echo "Usage: $0 <hostfile> <portfile>"
    echo "Error: Please provide exactly 2 files - a host file and a >
    exit 1
fi
```
#### Deliverable 2

<img width="524" height="390" alt="image" src="https://github.com/user-attachments/assets/54e827a5-32a3-4427-b0b1-0eedef687f23" />

<img width="1292" height="650" alt="image" src="https://github.com/user-attachments/assets/35b1ac2c-bf76-43d0-b9dd-9d576a6700fa" />

#### Deliverable 3

`/dev/tcp/$host/$port` is a special to bash and shells. It allows for direct interaction with tcp sockets. 

`/dev/tcp/`

Is a pseudo-device file that represents the TCP network stack within the shell. 

#### Deliverable 4 and 5

<img width="968" height="196" alt="image" src="https://github.com/user-attachments/assets/ec735a93-d3de-4f26-8c5b-182569a64305" />


<img width="967" height="178" alt="image" src="https://github.com/user-attachments/assets/76d16ccc-7505-453e-8f0b-a092ee59ed2d" />

This screenshot shows ports 22 and 3389 are open.

You will notice right away that the default nmap scan begins by an ICMP echo request, a SYN to 80 and 443 and an ICMP timestamp request.  It then SYN scans 1000 popular ports.  To see how it behaves against a given port, find one reported to be open (different from the example and observe the TCP FLAGS being invoked by client and server.  The following image shows the server responding with a SYN/ACK (meaning the port is open) similar to the one below.

#### Nmap single port

Restart a new wireshark capture and clear any display filters.  Run the following command:

`sudo nmap 10.0.5.31 -p 3389`

<img width="949" height="102" alt="image" src="https://github.com/user-attachments/assets/cd53df3f-e4b1-4ba1-9aed-f2c3f5ed44fa" />

`nmap 10.0.5.31 -p 3389`

<img width="973" height="235" alt="image" src="https://github.com/user-attachments/assets/f3087c93-3056-4e91-9fb5-9558f5ab7504" />


Look for traffic to and from port 3389.  Anything else is part of the default host discovery process.

I see no difference between the two scans.

<img width="633" height="435" alt="image" src="https://github.com/user-attachments/assets/15758dd9-db24-4732-a776-d07c84989a7c" />

### Limiting NMAP's host discovery with -Pn

I am still seeing no difference between sudo vs no sudo vs -Pn flag. 

<img width="936" height="198" alt="image" src="https://github.com/user-attachments/assets/53a0baff-74d7-4268-8cc6-3afbf79f143b" />

<img width="588" height="224" alt="image" src="https://github.com/user-attachments/assets/0472f784-d915-4cce-8206-b001a720fa3d" />



