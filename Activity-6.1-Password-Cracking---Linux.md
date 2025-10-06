# Lab 6.1 Cracking Linux Passwords with JtR and Hashcat

1. Download the seclists package to kali

Seclists: https://www.kali.org/tools/seclists/

`sudo apt install seclists`

2. Login as username: peregrin.took password: 28Peregrin

`ssh peregrin.took@10.0.5.21`

3. `sudo -i`

4. Dump the last 3 entries in /etc/passwd file to the terminal using tail

`tail -n 3 /etc/passwd`

<img width="441" height="64" alt="image" src="https://github.com/user-attachments/assets/dc3eacb1-3860-46c9-88eb-344206292105" />

5. As root, dump the last 3 entries in the /etc/shadow file to the terminal using tail. 

`tail -n 3 /etc/shadow`

<img width="957" height="116" alt="image" src="https://github.com/user-attachments/assets/f8db6620-8be4-4565-8869-e1a51d24497a" />

6. Copy the two excerpts to a week6 directory on kali and name them etc_passwd.txt and etc_shadow.txt respectively.

<img width="281" height="65" alt="image" src="https://github.com/user-attachments/assets/fcc96ac4-0b51-4522-bd7f-1bc98c659347" />

7. Use unshadow utility to create a file usable by John the Ripper(JtR)
`unshadow etc_passwd.txt etc_shadow.txt > cracklist.txt`

<img width="855" height="154" alt="image" src="https://github.com/user-attachments/assets/dbfe9840-77df-4c17-9baa-4b19fa941ad3" />



***

### Deliverable 1. Provide screenshots similar to the ones above showing the last 3 entries in /etc/passwd and /etc/shadow.

<img width="441" height="64" alt="image" src="https://github.com/user-attachments/assets/dc3eacb1-3860-46c9-88eb-344206292105" />

<img width="957" height="116" alt="image" src="https://github.com/user-attachments/assets/beb8bae5-47b3-4d27-b47e-933279c6389b" />

### Deliverable 2.

The shadow file includes the algorithm prefix. The first field is a value that tells you the hashing algorithm:

$1 = MD5
$2 = Blowfish
$2a = eksblowfish
$5 = SHA-256
$6 = SHA-512
$y = YesCrypt (New)

The server is using $6 = SHA-512

### Deliverable 3. Examine user Galadriel's shadow entry.

`galadriel:$6$rounds=1000$poPWvLT/CfA/sxS/$lHbu1oMqRV2aM18fkFPbJw25U2.POqhonSmaUpbzPIPVKl2IxS86Qq8q9v3fYu5Y6qlWwbmqekbL3g1vtPmlQ/:19143:0:99999:7:::`

What is the salt?

`poPWvLT/CfA/sxS/`

What is the hashed salt+password?

`lHbu1oMqRV2aM18fkFPbJw25U2.POqhonSmaUpbzPIPVKl2IxS86Qq8q9v3fYu5Y6qlWwbmqekbL3g1vtPmlQ/`

### Deliverable 4. Figure out how to use the unshadow utility to create a file usable by John the Ripper(JtR) and then crack the unshadowed files hashes using JtR. Provide a screenshot showing your results. 

