<img width="639" height="305" alt="Screenshot 2026-12-28 at 13 13 50" src="https://github.com/user-attachments/assets/7b0f4f47-3c9a-4937-976b-dc379ade2421" />

```
Nmap scan report for 10.48.146.68
Host is up (0.054s latency).
Not shown: 992 closed tcp ports (conn-refused)
PORT     STATE SERVICE       VERSION
88/tcp   open  kerberos-sec  Microsoft Windows Kerberos (server time: 2026-12-26 11:07:14Z)
135/tcp  open  msrpc         Microsoft Windows RPC
139/tcp  open  netbios-ssn   Microsoft Windows netbios-ssn
389/tcp  open  ldap          Microsoft Windows Active Directory LDAP (Domain: CONTROLLER.local, Site: Default-First-Site-Name)
464/tcp  open  kpasswd5?
593/tcp  open  ncacn_http    Microsoft Windows RPC over HTTP 1.0
636/tcp  open  ssl/ldap      Microsoft Windows Active Directory LDAP (Domain: CONTROLLER.local, Site: Default-First-Site-Name)
3389/tcp open  ms-wbt-server Microsoft Terminal Services
```

<img width="1316" height="326" alt="Screenshot 2026-12-26 at 22 11 19" src="https://github.com/user-attachments/assets/09091e4f-14ce-4e10-9c1f-da8f9fa9f287" />


## Powerview tool - enumeration tool that can be used similar to bloodhound but can be used for user enumeration as well like details about the domain users.

https://medium.com/@prajpatil29/active-directory-enumeration-with-powerview-23faef0696fc

<img width="1469" height="538" alt="Screenshot 2026-12-26 at 22 10 54" src="https://github.com/user-attachments/assets/6a456462-0686-475f-8699-252a75582f74" />


### SQLService - MYpassword123#

<img width="688" height="777" alt="Screenshot 2026-12-26 at 22 18 19" src="https://github.com/user-attachments/assets/cb54af8a-bdd0-4b62-9e16-7830a0dfd39b" />


executing **bloodhound** on **sqlservice** user.

https://medium.com/@shaamill1021/enumeration-using-bloodhound-sharphound-ac4de0cf5df2

```
 scp C:\Users\sqlservice\YmM2MWQ1NzYtYWFhYS00MjM1LThjYmQtYTE4ZDM4ZGFiNTFl.bin ananthreddy@192.168.157.116:/Users/ananthreddy/Downloads
```
**Domain admins ::**

<img width="866" height="543" alt="Screenshot 2026-12-28 at 14 49 10" src="https://github.com/user-attachments/assets/3a21db9a-7bdf-4760-a716-949ca1dbf064" />

**Kerberoastable Users ::**
<img width="1470" height="836" alt="Screenshot 2026-12-28 at 14 47 57" src="https://github.com/user-attachments/assets/8818c574-b6d5-4872-98eb-a5d8e653024b" />

**Kerberoasting ::**
- Service Principal Name(SPN) - given to service accounts in the domain and if these SPN given normal user permissions instead of system  user permission. it is vulnerable.
- Request a service ticket (TGS): Using a valid domain account's Ticket Granting Ticket (TGT), the attacker asks the Domain Controller's KDC for a TGS for that SPN.
- Extract the encrypted blob: Part of the TGS is encrypted with a key derived from the target service account's password hash.
- Crack offline: The attacker takes the extracted ticket off the network and runs dictionary or brute-force guesses (often using Hashcat mode 13100 or John the Ripper).


   
