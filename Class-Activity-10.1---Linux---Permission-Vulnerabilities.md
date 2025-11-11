# Class Activity 10.1 - Linux - Permission Vulnerabilities

### suid programs

The following 'C' program prints out the "effective user name" of the running process as opposed to the user who invoked that process. So if bob runs this program, bob would be printed out.  If it is run as sudo, root would be printed out.  If the suid bit is set, the owner of the file will be the effective user.  So if root owns the file and bob runs it, the effective user will be root.

File name: effective_user.c

```sh
#include <stdlib.h>
#include <pwd.h>
#include <stdio.h>
#include <unistd.h>

int main(int argc, char *argv[]) {
	struct passwd *pw;
	uid_t uid;

	uid = geteuid();
	pw = getpwuid(uid);

	if (pw) {
		puts (pw->pw_name);
		exit (EXIT_SUCCESS);
	} else {
		puts ("Error");
		exit (EXIT_FAILURE);
	}
}

```

#### Deliverable 1. Using the code above, create a file called effective_user.c and compile and execute the file as a normal user and using sudo. 

<img width="718" height="526" alt="image" src="https://github.com/user-attachments/assets/11ac1df2-0994-44d4-8f84-068b07b906fa" />


#### Deliverable 2. What are the octal (numeric) permissions of the effective_user program? Using ls -l you should be able to calculate these permissions, you can also use the "stat" program as a shortcut. Remember r=4,w=2, x=1, and "-" is a 0

<img width="1194" height="856" alt="image" src="https://github.com/user-attachments/assets/96334a8e-bdf5-47bc-94c1-524676e5efc6" />

Note the leading 4 in the octal code.  This indicates a suid executable (the 'x' is implied).

#### Deliverable 3. Figure out how to change the ownership of your c program executable such that the file is owned by user: root and group: root. Once you've done that, add the suid bit to the program (this is shown in the screenshot) and execute the program as a normal user.

change ownership: sudo chown root effective_user


change group: sudo chgrp root effective_user


changes the SUID: sudo chmod u+s effective_user


<img width="838" height="424" alt="image" src="https://github.com/user-attachments/assets/fe80e676-a399-4b31-a9d6-55dcaa6a30a8" />

#### Deliverable 4. How to search for all SUID files with normal user permissions and pipe errors out.


Source: https://unix.stackexchange.com/questions/180867/how-to-search-for-all-suid-sgid-files

`find / -perm -4000 -print 2>/dev/null `

<img width="738" height="1188" alt="image" src="https://github.com/user-attachments/assets/263af399-62ac-4b87-9b61-4334ac0c8cf6" />


#### Deliverable 5. A suid program has been hidden on rocky (10.0.17.200). Please hunt it down. Provide a screenshot that shows the command and file found.  It will be obvious and the name will start with a 'b'.


<img width="972" height="854" alt="image" src="https://github.com/user-attachments/assets/2d36ce5f-aa59-453f-9e8d-13caeda85f2b" />


#### Deliverable 6. Consider the following screenshot. This user created a file under /etc/ that is world writable. 
Were this file to be of any security relevance, this could be a problem. Create such a file, and figure out how to find it. Show your command.


```sh
sudo nano /etc/ROXIRULES.txt
sudo chmod o+w /etc/ROXIRULES.txt 
find /etc -type f -perm -002 2>/dev/null
```

<img width="742" height="144" alt="image" src="https://github.com/user-attachments/assets/caba3610-89c4-4c25-b7a8-d7b7e607f74c" />

#### Deliverable 7. A world writable file has been hidden on rocky. Please hunt it down. Provide a screenshot that shows the command and file found. It will start with an 's'. (note, the sys and proc directories will give you a lot of false positives)

`find /etc -type f -perm -002 2>/dev/null`


<img width="750" height="158" alt="image" src="https://github.com/user-attachments/assets/97b9f521-3327-450e-9239-a52ab3f8744a" />

`find / -type f -perm /o+w 2>/dev/null | grep -v "^.*sys.*"`

#### Deliverable 8

SUID/SGID are Unix/Linux permissions that allow users to execute files with the file owner’s or group’s privileges, often root. Adversaries exploit misconfigured SUID/SGID binaries to gain elevated access or persistence. The detection rule identifies processes running with root privileges but initiated by non-root users, flagging potential misuse of SUID/SGID permissions.

# Linux Permission Vulnerabilities - Quick Reference

## Understanding SUID
- SUID bit allows programs to run with the owner's permissions
- If root owns a SUID file, anyone running it executes as root
- Displayed as `s` in owner execute position: `-rwsr-xr-x`
- Octal: Leading `4` indicates SUID (e.g., `4755`)

## Permission Calculation
- `r` = 4, `w` = 2, `x` = 1, `-` = 0
- Example: `-rwxrwxr-x` = `0775`
- Example: `-rwsr-xr-x` = `4755` (SUID bit set)

## SUID Commands

| Task | Command |
|------|---------|
| Compile C program | `gcc effective_user.c -o effective_user` |
| Run as normal user | `./effective_user` |
| Run with sudo | `sudo ./effective_user` |
| View permissions (long format) | `ls -l effective_user` |
| View permissions (octal) | `stat effective_user` |
| Change owner to root | `sudo chown root effective_user` |
| Change group to root | `sudo chgrp root effective_user` |
| Set SUID bit | `sudo chmod u+s effective_user` |
| Find all SUID files | `find / -perm -4000 -print 2>/dev/null` |

## World Writable Commands

| Task | Command |
|------|---------|
| Create world writable file | `sudo chmod o+w /etc/filename.txt` |
| Find world writable files in /etc | `find /etc -type f -perm -002 2>/dev/null` |
| Find world writable (exclude /proc, /sys) | `find / -type f -perm /o+w 2>/dev/null | grep -v "^/sys\|^/proc"`|