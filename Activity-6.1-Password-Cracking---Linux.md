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

8. Extract the rockyou

`sudo gunzip /usr/share/wordlists/rockyou.txt.gz`

9. Password is gandalfrockyou   (gandalf.grey) 

`john --wordlist=/usr/share/wordlists/rockyou.txt cracklist.txt       `
 
<img width="838" height="285" alt="image" src="https://github.com/user-attachments/assets/de799b71-7d3f-4d36-a53f-4d344b394f8b" />

10. Reverse engineer the shadow file using Python `python3 reversehash.py`

```sh
with open('etc_shadow.txt') as f:
    for line in f:
        if line.strip():
            username, hash_field = line.split(':')[:2]
            parts = hash_field.split('$')
            
            print(f"User: {username}")
            print(f"Rounds: {parts[2].split('=')[1]}")
            print(f"Salt: {parts[3]}")
            print(f"Hash: {hash_field}")
            print("-" * 80)
```

<img width="1035" height="284" alt="image" src="https://github.com/user-attachments/assets/9844fd90-eb69-4668-8b6b-dafc2b603901" />


***

## Using Hashcat

1. Remove usernames `cat etc_shadow.txt | cut -d: -f2 > hashes.txt`

2. Run `hashcat -m 1800 -a 0 -o crackedcat.txt hashes.txt /usr/share/wordlists/rockyou.txt`

**getting issue**

<img width="698" height="142" alt="image" src="https://github.com/user-attachments/assets/205f4d0f-6fba-49e0-bad6-51b7373a5154" />


***

#### Troubleshooting

1. `sudo apt install pocl-opencl-icd`

2. Reboot

3. Failed Hashcat requires OpenCL/GPU which isn't available in your VM

4. Added sudo and removed all but one hash 

`sudo hashcat -m 1800 -a 0 -o cracked.txt ghash.txt /usr/share/wordlists/rockyou.txt --force `

<img width="952" height="104" alt="image" src="https://github.com/user-attachments/assets/a35a585b-e45c-411a-b224-6c9226f5a79a" />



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

<img width="838" height="285" alt="image" src="https://github.com/user-attachments/assets/23f3bd32-d1e8-4508-af6e-6f53708e9a7b" />
<img width="808" height="365" alt="image" src="https://github.com/user-attachments/assets/0c293b9c-1ee9-44e2-bead-abc370af00da" />


### Deliverable 5. Let's see if you can reverse engineer the shadow file using python. The grayed out area has the plaintext password for gandalf. In the clear text part, you can see the rounds and the salt. Provide a screenshot similar to the one below. Use Boromir or Galadriel's shadow entry.

<img width="1049" height="290" alt="image" src="https://github.com/user-attachments/assets/5f77c60d-3abc-4dca-89bf-59341ae035e2" />

### Deliverable 6. Crack at least one of the hashes using hashcat and show the result in a screenshot similar to the one below:

<img width="952" height="104" alt="image" src="https://github.com/user-attachments/assets/f9e915dc-0ed8-4a93-ba61-9ec3baf26dfd" />

### Deliverable 7. Password Vault

[Password Vault](https://github.com/InaFricke/SEC-335-Wiki/wiki/Cracked-Password-Vault)

### Deliverable 8. 

[Password Cracking](https://github.com/InaFricke/SEC-335-Wiki/wiki/Password-Cracking)

### Deliverable 9. As always, reflect on this lab and any challenges or areas you are not clear on. What do you think about password generators and managers now?

I like password managers. I am not sure if it's better to use them or not. I had issues with hashcat and am not entirely sure why it started working. 