# NASYRON | Reconnaissance & Enumeration Toolkit

This page documents four tools currently included in the NASYRON learning toolkit. The goal is to explain what each tool is for and what concepts are being studied—not to claim professional mastery.

> **Authorised-use boundary:** Practise only against systems you own, intentionally vulnerable training labs, or systems for which you have explicit permission. Do not use discovery or fuzzing tools against random public targets.

## 1. Amass — attack-surface mapping

**Purpose:** Amass is an open-source toolset for external attack-surface mapping and asset discovery.

**Learning focus**
- Understand domains, subdomains and DNS relationships.
- Learn the difference between passive information gathering and active validation.
- Organise findings and distinguish verified observations from unconfirmed leads.

**Portfolio evidence to add:** A redacted lab diagram or notes explaining the discovery concepts, with the lab scope stated clearly.

Official project: https://github.com/owasp-amass/amass

## 2. DIRB — web content discovery

**Purpose:** DIRB is a web-content discovery tool that uses wordlists to check for paths and resources on a web server.

**Learning focus**
- Understand how web paths and resources are structured.
- Learn what wordlists contribute to content discovery.
- Interpret response differences in an authorised practice environment.

**Portfolio evidence to add:** A screenshot from a local training target, with the target address and any sensitive information removed.

Project website: https://dirb.sourceforge.net/

## 3. ffuf — web fuzzing

**Purpose:** ffuf is a fast web fuzzer. It helps learners understand how applications respond to varying inputs in controlled tests.

**Learning focus**
- Understand the concept of an input position in a request.
- Compare response patterns without assuming every difference is a vulnerability.
- Record the test scope, observations and limitations.

**Portfolio evidence to add:** A redacted screenshot from a local lab and a short explanation of what the response differences taught you.

Official project: https://github.com/ffuf/ffuf

## 4. Crunch — wordlist generation

**Purpose:** Crunch is a wordlist-generation utility for creating test data from defined character sets and length or pattern constraints.

**Learning focus**
- Understand how character sets and length ranges affect generated data.
- Learn why wordlist size can grow rapidly.
- Use small, controlled datasets for lab demonstrations.

**Portfolio evidence to add:** A brief explanation of the input constraints and generated test-data properties. Do not publish real passwords or sensitive wordlists.

Kali documentation: https://www.kali.org/tools/crunch/

## Current learning status

These tools are part of an ongoing hands-on learning journey. Inclusion here means the tool has been studied or practised; it is not a claim of expert-level mastery or certification.

## Suggested write-up template

For each future lab note, record:
1. **Objective** — what concept you wanted to understand.
2. **Scope** — the owned or authorised lab environment.
3. **Tool role** — why the tool was relevant.
4. **Observations** — what you saw, with sensitive details removed.
5. **Limitations** — what the result does and does not prove.
6. **Lessons learned** — what you would improve next time.
