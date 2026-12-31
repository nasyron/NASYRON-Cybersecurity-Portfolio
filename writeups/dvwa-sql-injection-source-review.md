---
title: "DVWA SQL Injection — Source-Code Review"
permalink: /writeups/dvwa-sql-injection-source-review/
---

# DVWA SQL Injection — Source-Code Review

**Author:** NASYRON  
**Date:** 31 December 2026  
**Lab:** Kali Linux + Metasploitable 2 (isolated VMware lab)  
**Application:** Damn Vulnerable Web Application (DVWA)  
**Module:** SQL Injection  
**DVWA security level:** Low

> **Scope and safety:** This exercise was performed only against the intentionally vulnerable Metasploitable 2 virtual machine in my own isolated lab. Do not expose Metasploitable 2 or DVWA to public or untrusted networks.

## Objective

Understand how DVWA receives a user-supplied ID, constructs a database query, and why directly combining untrusted input with SQL can create an SQL injection risk.

## Lab setup and connectivity

- Kali Linux (testing VM): `192.168.193.128`
- Metasploitable 2 (lab target): `192.168.193.130`
- Network: VMware private lab subnet `192.168.193.0/24`
- Connectivity check: four ICMP packets sent, four received, zero packet loss.
- Web application opened in Firefox at the target's private HTTP address.

These addresses are private lab addresses and are not public targets.

## Reconnaissance observation

An Nmap service/version scan identified the target as online and reported HTTP on TCP port 80, including Apache HTTP Server 2.2.8. The scan also identified other services; this writeup focuses on the web application review.

Command used:

```bash
nmap -sV 192.168.193.130
```

## DVWA input-response observation

I logged in to the DVWA instance and selected the **Low** security level for this controlled learning exercise.

In the SQL Injection module, I entered the ordinary numeric value `1`. The application returned:

- User ID: `1`
- First name: `admin`
- Surname: `admin`

This was a normal input/response observation. **It did not demonstrate a successful SQL injection exploit.**

## Source-code review

The DVWA source viewer showed the following relevant pattern (trimmed to the lines visible during the review):

```php
$id = $_GET['id'];

$getid = "SELECT first_name, last_name
          FROM users
          WHERE user_id = '$id';";

$result = mysql_query($getid);
```

### What the code does

1. `$_GET['id']` reads the `id` parameter from the URL query string.
2. The application inserts that value directly into the SQL statement.
3. `mysql_query()` sends the constructed statement to the database.

### Security observation

The user-controlled value is concatenated into SQL rather than passed separately as data. Without safe parameter binding, input may alter the meaning of a database query. This is the insecure coding pattern that creates SQL injection risk.

## Recommended remediation

Use parameterized queries (prepared statements) so that SQL instructions and user-supplied values remain separate. For example, with PHP PDO:

```php
$stmt = $pdo->prepare(
    'SELECT first_name, last_name FROM users WHERE user_id = ?'
);
$stmt->execute([$id]);
```

Also validate input according to the expected data type, use a database account with only the permissions it needs, and avoid exposing raw database errors to end users.

## Key learning

- A URL query parameter can be read with PHP's `$_GET`.
- Direct string concatenation of user input into SQL is unsafe.
- Prepared statements are a primary defence against SQL injection.
- A normal record lookup is not proof that an injection vulnerability has been exploited.
- Findings should distinguish observed behaviour from conclusions that have not been tested.

## Evidence gallery

The following screenshots document the work completed in the isolated VMware lab. They show the lab environment, connectivity checks, Nmap service/version detection, DVWA access, the normal input response, and the SQL Injection source viewer.

![DVWA lab evidence 1](../evidence/DVWA-SQL-Injection/image-1798718381063.jpg)

![DVWA lab evidence 2](../evidence/DVWA-SQL-Injection/image-1798718438139.jpg)

![DVWA lab evidence 3](../evidence/DVWA-SQL-Injection/image-1798718449413.jpg)

![DVWA lab evidence 4](../evidence/DVWA-SQL-Injection/image-1798718497358.jpg)

![DVWA lab evidence 5](../evidence/DVWA-SQL-Injection/image-1798718546322.jpg)

![DVWA lab evidence 6](../evidence/DVWA-SQL-Injection/image-1798718585411.jpg)

![DVWA lab evidence 7](../evidence/DVWA-SQL-Injection/image-1798718635967.jpg)

![DVWA lab evidence 8](../evidence/DVWA-SQL-Injection/image-1798718759325.jpg)

![DVWA lab evidence 9](../evidence/DVWA-SQL-Injection/image-1798718803984.jpg)

![DVWA lab evidence 10](../evidence/DVWA-SQL-Injection/image-1798718915251.jpg)

## Evidence and limitations

Ten lab screenshots are stored in the repository and displayed above. The observations are limited to the screenshots and actions completed in the lab; no data extraction, authentication bypass, or successful SQL injection exploitation is claimed.

## Status

**Completed:** Lab connectivity, Nmap service detection, DVWA access, normal input-response observation, and source-code review.  
**Not claimed:** Successful SQL injection exploitation or a full vulnerability assessment.
