---
title: HTB Access
author: kei5uke
draft: true
description: Writeup for HTB Access
tags:
  - windows
  - writeup
---
# Enumeration
```bash
21/tcp open  ftp     Microsoft ftpd
| ftp-anon: Anonymous FTP login allowed (FTP code 230)
|_Can't get directory listing: PASV failed: 425 Cannot open data connection.
| ftp-syst: 
|_  SYST: Windows_NT
23/tcp open  telnet  Microsoft Windows XP telnetd
| telnet-ntlm-info: 
|   Target_Name: ACCESS
|   NetBIOS_Domain_Name: ACCESS
|   NetBIOS_Computer_Name: ACCESS
|   DNS_Domain_Name: ACCESS
|   DNS_Computer_Name: ACCESS
|_  Product_Version: 6.1.7600
80/tcp open  http    Microsoft IIS httpd 7.5
|_http-server-header: Microsoft-IIS/7.5
| http-methods: 
|   Supported Methods: OPTIONS TRACE GET HEAD POST
|_  Potentially risky methods: TRACE
|_http-title: MegaCorp
Service Info: OSs: Windows, Windows XP; CPE: cpe:/o:microsoft:windows, cpe:/o:microsoft:windows_xp
```

# Services
## FTP 21

```
ftp> dir                                                                       
200 PORT command successful.
125 Data connection already open; Transfer starting.
08-23-18  08:16PM       <DIR>          Backups
08-24-18  09:00PM       <DIR>          Engineer
```

Got backup.mdb and 'Access Control.zip' from there.

### backup.mdb
Backup.mdb is MS access database file, and one of the table contains user auth info.

![[Pasted image 20261103070201.png]]

### Access Control.zip
I opened with 7z command: 7z x Access_control.zip
I used the password from backup.mdb
![[Pasted image 20261103071814.png]]
security:4Cc3ssC0ntr0ller


## HTTP 80
![[Pasted image 20261102231813.png]]
![[Pasted image 20261102231729.png]]
I don't see anything interesting here.
## Telnet 23
I used the credential from ftp service to login
![[Pasted image 20261103072126.png]]
![[Pasted image 20261103072202.png]]


# Shell
- WinPEAS does not work