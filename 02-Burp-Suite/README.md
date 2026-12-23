
# Burp Suite — Practical Web Security Labs

**Brand:** NASYRON  
**Focus:** Web Application Security | Authentication Security | Ethical Hacking

## Overview

This directory contains practical learning notes and documented exercises completed using Burp Suite Professional in authorised training environments.

## Tools Used

- Burp Suite Professional
- Proxy
- Repeater
- Intruder
- PortSwigger Web Security Academy

## Practical Case Studies

### 01. Username Enumeration via Different Responses

**Platform:** PortSwigger Web Security Academy

**Category:** Authentication Vulnerabilities

**Difficulty:** Apprentice

**Status:** Completed

#### Objective

Understand how differences in authentication error messages can reveal whether a username exists within a web application.

#### Methodology

1. Accessed the authorised PortSwigger training lab.
2. Captured the login HTTP request using Burp Proxy.
3. Inspected the request and server response using Repeater.
4. Examined authentication response differences using Burp Intruder.
5. Completed the lab and verified the successful result through the Academy interface.

#### Key Observations

- The login form submitted credentials using an HTTP POST request.
- The application returned different error messages for different authentication outcomes.
- An invalid username response differed from an incorrect password response.
- The lab was successfully completed.

#### Security Impact

Different authentication error messages may allow username enumeration, helping an attacker identify valid accounts.

#### Recommended Remediation

- Use generic authentication error messages.
- Apply rate limiting to authentication attempts.
- Monitor repeated failed login attempts.
- Implement appropriate account protection mechanisms.
- Avoid exposing unnecessary account information through responses.

#### Learning Outcomes

- Understanding HTTP POST requests.
- Inspecting HTTP requests and responses.
- Using Burp Proxy and Repeater.
- Understanding Burp Intruder.
- Recognising username enumeration.
- Understanding authentication security and remediation.

#### Evidence

Screenshots documenting the practical exercise are stored in the `Screenshots` directory.

---

**Disclaimer:** This case study documents learning performed in an authorised PortSwigger Web Security Academy environment. It is an educational exercise and does not represent a professional security assessment of a production application.
