# web-app-security-notes

Study notes and lab writeups from my web application security coursework at NTI (Penetration Testing and Application Security) and ITI (Cyber Security, 126 hours).

I am a final-year cybersecurity student. This repository is what I am learning, written in my own words as I go. It is not a portfolio of professional engagements, and nothing in it was collected from a system I did not own or have written permission to test.

## How it is organised

```
notes/     one explainer per OWASP Top 10 (2021) category
labs/      writeups of labs I actually ran in the courses
```

The `notes/` files explain a category: what the flaw is, why it happens, how it is prevented, and a pointer to the OWASP page and a public example. They are explainers, not reports.

Anything that says what I ran, what request I sent or what came back belongs in `labs/`, and only appears there once I have actually done it.

## OWASP Top 10 (2021) progress

| # | Category | Note | Status |
|---|----------|------|--------|
| A01 | Broken Access Control | [notes/01-broken-access-control.md](notes/01-broken-access-control.md) | Explainer written, lab writeup pending |
| A02 | Cryptographic Failures | not started | Not started |
| A03 | Injection | not started | Not started |
| A04 | Insecure Design | not started | Not started |
| A05 | Security Misconfiguration | not started | Not started |
| A06 | Vulnerable and Outdated Components | not started | Not started |
| A07 | Identification and Authentication Failures | not started | Not started |
| A08 | Software and Data Integrity Failures | not started | Not started |
| A09 | Security Logging and Monitoring Failures | not started | Not started |
| A10 | Server-Side Request Forgery | not started | Not started |

## Ground rules

Labs in this repository are run only inside the course environment or on my own machine. See [ETHICS.md](ETHICS.md).
