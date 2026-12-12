# DarkTrust

## Recon

```
ananthreddy@ananth-macbook Downloads % nmap -sV darktrust.htb
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-11 21:19 +0530
Nmap scan report for darktrust.htb (10.129.7.180)
Host is up (0.31s latency).
Not shown: 998 filtered tcp ports (no-response)
PORT     STATE SERVICE       VERSION
443/tcp  open  ssl/https?
3389/tcp open  ms-wbt-server Microsoft Terminal Services
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows
```

### 443 - https

<img width="1470" height="837" alt="Screenshot 2026-12-11 at 21 33 15" src="https://github.com/user-attachments/assets/c39150e2-dd37-4764-b8a4-2b73a9d982d4" />

static website describing with no hidden directories or sub domains. no interactive fields like search field or site navigation options.

**response headers**

<img width="829" height="224" alt="Screenshot 2026-12-11 at 21 41 48" src="https://github.com/user-attachments/assets/0f80e203-928d-4a18-8bc2-6a9ca5cf89fb" />

<h4>x-powered-by: ASP.NET</h4>

**What is ASP.NET ?**

ASP - Active Server Pages

.NET - framework for creating dynamic web pages on windows. **Framework** is like a abstraction layer that handles our http requests
dynamically.

for example, if we build a LAMP stack website, we will be writing code for every logic like authorization but we can use framework that
contains pre written code that helps us to implement authorization with a single line of code using some function.

<img width="486" height="303" alt="Screenshot 2026-12-12 at 11 08 46" src="https://github.com/user-attachments/assets/9b2b0caa-ea38-4997-942d-56298e40c382" />

### NemesIIS  (CVE - 2026 - 142748)

**IIS - windows based Webserver.**

VBCodeGenerator, generates ```.vb``` files, files created from ```.aspx``` files so that the compiler will understand. compiler cannot understand ```.aspx``` files to create runtime ```.dll``` files after compiling.

VBCodeGenerator writes the destination of the file that it should store that ```.vb``` file.This is a user controlled field, attacker can
control these with http request that he send to the server.

<h6>POC</h6>

https://github.com/cleverg0d/NemesIIS-CVE-2026-142748/tree/main

<img width="494" height="123" alt="Screenshot 2026-12-12 at 11 52 11" src="https://github.com/user-attachments/assets/f9dc95bb-5fd3-420f-98e7-0861dced3f61" />

user :: svc_web

in /svc_web/Desktop/user.txt 

## User flag ::
```
fc5fe39506801086d51a4d2e3c51a564
```

