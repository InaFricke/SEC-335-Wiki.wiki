# Class Activity 9.1 SQLi Review

You were exposed to basic SQL Injection in SEC260 - Web and Application Security.  It is a very common method of exploitation and deserves some consideration and review in this class.

## Preparation

Mysqld configuration on Kali (it was already installed.

### Deliverables

1.  Display the Login name and password for arbitrary user

<img width="840" height="380" alt="image" src="https://github.com/user-attachments/assets/e611f2d3-5e49-4931-9eb0-8182e8a7a6bc" />

2.  Error condition when number of columns are exceeded

`http://127.0.0.1:8090/Less-1/?id=1%27%20union%20all%20select%201,2,3,4%20--+`
<img width="959" height="415" alt="image" src="https://github.com/user-attachments/assets/68f098f7-d2bb-49c6-a4fc-cc8a4e6e39f0" />

3.  A Union select that displays your own value for login name and password

<img width="968" height="488" alt="image" src="https://github.com/user-attachments/assets/1c464da1-cb21-4aac-84fe-4673b6792c0c" /> 

4.  Another union that displays the mysql user and database
5.  A union that dumps all the tables in the current database
6.  A union that dumps all the usernames and passwords

Deliverable 7.  Figure out how to run sqlmap against the vulnerable uri:  http://127.0.0.1:8090/Less-1?id=1
●    Run this using Medium Difficulty and Intermediate Enumeration.
●    Figure out how to dump the contents of the users table in the security database.
●    Provide a screenshot showing the results of dumping the user's table.