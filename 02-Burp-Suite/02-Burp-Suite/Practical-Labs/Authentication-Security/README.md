# Case Study 01: Username Enumeration and Password Identification via Different Responses

## 1. Lab Information

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Topic | Authentication Security |
| Vulnerability | Username Enumeration |
| Difficulty | Apprentice |
| Tool | Burp Suite Professional |
| Lab Status | Solved |

## 2. Objective

To understand how inconsistent login error messages can disclose whether a username is valid, and how this weakness can affect application security.

## 3. Testing Environment

- PortSwigger Web Security Academy training lab
- Burp Suite Professional
- Burp Proxy
- Burp Repeater
- Burp Intruder

All testing was conducted within the authorised training environment.

## 4. Practical Methodology

### Stage 1: Request Interception

Captured the login request using Burp Proxy.

Observed:
- HTTP method: POST
- Endpoint: `/login`
- Login parameters: username and password

### Stage 2: Request Analysis

Sent the captured request to Burp Repeater to inspect the request and server response.

### Stage 3: Authentication Response Analysis

Used Burp Intruder to examine differences in application responses.

Observed:
- Invalid username response.
- Incorrect password response.
- Differences in response content and length.

### Stage 4: Lab Completion

Completed the authentication exercise and verified the success message displayed by PortSwigger Web Security Academy.

## 5. Security Finding

**Finding:** Username Enumeration Through Different Responses

**Description:** The application disclosed different authentication error messages depending on the authentication outcome.

**Potential impact:** An attacker may identify valid usernames, increasing the risk of targeted account attacks.

## 6. Recommended Remediation

1. Return generic login error messages.
2. Implement appropriate rate limiting.
3. Monitor repeated authentication failures.
4. Apply secure account protection measures.
5. Avoid revealing account existence through response differences.

## 7. Key Learning Outcomes

- HTTP request interception and analysis.
- Authentication response analysis.
- Practical use of Burp Proxy.
- Practical use of Burp Repeater.
- Understanding Burp Intruder.
- Identifying username enumeration.
- Understanding defensive authentication controls.

## 8. Evidence

See the `Screenshots/` folder for visual evidence of the practical exercise.

## 9. Conclusion

This exercise provided practical exposure to authentication security testing using Burp Suite Professional. It demonstrated how inconsistent login responses can disclose account information and why generic error handling is important.

**Status: Successfully Completed**

---

*NASYRON | Cybersecurity Learning Portfolio*
