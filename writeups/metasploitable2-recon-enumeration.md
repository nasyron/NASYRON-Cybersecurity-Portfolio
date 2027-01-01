---
title: "Metasploitable 2 — Reconnaissance & Enumeration"
permalink: /writeups/metasploitable2-recon-enumeration/
---

# Metasploitable 2 — Reconnaissance & Enumeration

**Author:** NASYRON  
**Date:** 1 January 2027  
**Environment:** Kali Linux and Metasploitable 2 on VMware  
**Target:** `192.168.193.130` (private lab address)  
**Scope:** Owned, intentionally vulnerable virtual-machine lab

> **Safety and scope:** All observations in this writeup came from my isolated training lab. The private IP address is lab-only. This is not a report about a public or third-party system.

## Objective

Practise the reconnaissance and enumeration workflow: confirm a lab host is reachable, identify exposed services, inspect web technologies, review web-server observations, and gather SMB information.

## 1. Host discovery and TCP service identification

The target responded to a connectivity check. A host-discovery-disabled Nmap scan (`-Pn`) was also used because host discovery can behave differently in virtual lab networks.

The observed TCP services included:

| Port | Service reported by Nmap |
|---:|---|
| 21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 111 | rpcbind |
| 139 | NetBIOS / SMB |
| 445 | Microsoft-DS / SMB |
| 512–514 | Remote shell/login services |
| 1099 | Java RMI registry |
| 1524 | ingreslock (service label reported by Nmap) |
| 2049 | NFS |
| 2121 | FTP |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 5900 | VNC |
| 6000 | X11 |
| 6667 | IRC |
| 8009 | AJP13 |
| 8180 | HTTP |

A later service/version scan identified examples including vsftpd 2.3.4, OpenSSH 4.7p1, Apache HTTP Server 2.2.8, Samba 3.x–4.x, MySQL 5.0.51a, PostgreSQL 8.3.x, and Apache Tomcat/Coyote on port 8180.

**Interpretation:** An open port indicates that a service is accepting connections on that port. The service name and version are identification results, not proof that the service is exploitable.

## 2. Default Nmap script observations

The default script scan (`-sC`) returned additional service information. For example, the DNS script output showed BIND version 9.4.2, and the HTTP script output identified the page title as **Metasploitable2 - Linux**.

## 3. Web technology identification with WhatWeb

WhatWeb was used to inspect the two observed HTTP endpoints.

### Port 80

The result included:
- HTTP response: `200 OK`
- Server: Apache 2.2.8 (Ubuntu), DAV/2
- PHP: 5.2.4-2ubuntu5.10
- Page title: Metasploitable2 - Linux
- WebDAV: 2

### Port 8180

The result included:
- HTTP response: `200 OK`
- Server technology: Apache-Coyote/1.1
- Powered by: Tomcat
- Page title: Apache Tomcat/5.5

**Interpretation:** `200 OK` means the HTTP request was successfully handled. WhatWeb fingerprints technologies and response headers; it does not by itself confirm a security vulnerability.

## 4. Web-server checks with Nikto

Nikto reported several observations on the port 80 web service, including:
- Directory indexing reported at `/icons/`.
- The `X-Powered-By` response header disclosed a PHP version.
- HTTP TRACE was reported as enabled; the tool associated this with a possible Cross-Site Tracing concern.
- Apache content-negotiation / MultiViews was reported as enabled.
- Nikto warned that the server's response to unusual HTTP methods could cause false positives.

These are scanner findings that require manual validation. They should not be treated as confirmed exploitable vulnerabilities solely because the scanner reported them.

## 5. SMB enumeration with Enum4linux

Enum4linux retrieved information from the lab host's SMB service.

### Observed results

- An SMB session was allowed with an empty username and password (anonymous/null-session behaviour was reported).
- Workgroup name: `WORKGROUP`.
- Samba identification: `Samba 3.0.20-Debian` (as shown in the server-information output).
- The tool reported Unix platform information.
- Account names displayed in the enumeration output included: `games`, `nobody`, `bind`, `proxy`, `syslog`, `user`, `www-data`, `root`, and `news`.

**Important limitation:** Discovering account names does not prove that those accounts can log in. The enumeration output is evidence of information disclosure through the lab's SMB configuration, not proof of account compromise.

## 6. UDP scan note

A UDP scan was attempted during the lab session. No UDP port findings are recorded in this writeup because a clear final UDP result is not included in the available evidence. TCP and UDP results must be documented separately.

## Key learning

1. Nmap helps identify reachable hosts and exposed TCP services.
2. Service/version detection provides clues about the software running behind open ports.
3. Default Nmap scripts can collect additional protocol-specific information.
4. WhatWeb identifies web technologies and headers; an HTTP 200 response is not a security verdict.
5. Nikto findings need manual verification and may include false positives.
6. Enum4linux can reveal SMB configuration, workgroup details and account names.
7. Enumeration findings must be separated from confirmed vulnerabilities and successful exploitation.

## Evidence and limitations

This writeup records the observations visible in the lab session. Screenshots for this specific enumeration exercise have not yet been added to the repository. No exploitation, credential use, privilege escalation, or access to any system outside the isolated lab is claimed.

## Status

**Practised:** Nmap host/port and service identification, default script scan, WhatWeb technology identification, Nikto web-server checks, and Enum4linux SMB enumeration.  
**Not claimed:** Successful exploitation or a complete vulnerability assessment.
