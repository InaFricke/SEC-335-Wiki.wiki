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