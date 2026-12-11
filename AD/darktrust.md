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

