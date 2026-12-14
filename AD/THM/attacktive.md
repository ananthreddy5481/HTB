```
PORT     STATE SERVICE       VERSION
53/tcp   open  domain        Simple DNS Plus
80/tcp   open  http          Microsoft IIS httpd 10.0
88/tcp   open  kerberos-sec  Microsoft Windows Kerberos (server time: 2026-12-14 12:06:56Z)
135/tcp  open  msrpc         Microsoft Windows RPC
139/tcp  open  netbios-ssn   Microsoft Windows netbios-ssn
389/tcp  open  ldap          Microsoft Windows Active Directory LDAP (Domain: spookysec.local, Site: Default-First-Site-Name)
445/tcp  open  microsoft-ds?
464/tcp  open  kpasswd5?
593/tcp  open  ncacn_http    Microsoft Windows RPC over HTTP 1.0
636/tcp  open  tcpwrapped
3268/tcp open  ldap          Microsoft Windows Active Directory LDAP (Domain: spookysec.local, Site: Default-First-Site-Name)
3269/tcp open  tcpwrapped
3389/tcp open  ms-wbt-server Microsoft Terminal Services
5985/tcp open  http          Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
Service Info: Host: ATTACKTIVEDIREC; OS: Windows; CPE: cpe:/o:microsoft:windows
```

```80``` -  is nothing a default website for iis website.

nxc - replacement for CrackMapExec. used to enumerate AD related services like ldap,smb,winrm etc.

```
nxc smb attacktive.thm 
SMB           10.49.156.157   445    ATTACKTIVEDIRECTORY [*] Windows 10 / Server 2019 Build 17763 x64 (name:ATTACKTIVEDIRECTORY) (domain:spookysec.local) (signing:True) (SMBv1:False) (Null Auth:True) (DC:True)

```

<img width="1469" height="678" alt="Screenshot 2026-12-14 at 22 37 23" src="https://github.com/user-attachments/assets/12a7d24e-82a1-44b3-8cdd-438421baae70" />


rid brute forcing -- brute forcing the rid of the domain objects(users, groups, system users). relative identifier is used to identify each 
object uniquely.

we brute forced it to find the users present.

smbclient is not exposing the shares for the anonymous users.

**Kerberos username enumeration using Nmap**

Enumerating 88 port Kerberos network authentication protocol using nmap to find the users present.

users.txt contain users that we got from above rid brute forcing.

<img width="1328" height="1228" alt="image" src="https://github.com/user-attachments/assets/329b7913-67a7-4c47-af68-4340ec14558a" />

both the users are domain users only controlled by domain controller itself but the above users are only identified by the kerberos.  
