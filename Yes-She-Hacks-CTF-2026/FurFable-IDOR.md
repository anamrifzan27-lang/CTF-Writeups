# FurFable — Insecure Direct Object Reference (IDOR)

**Platform:** Yes She Hacks CTF 2026  
**Challenge:** FurFable  
**Category:** Web Exploitation  
**Difficulty:** Beginner  
**Points:** 100  
**Status:** Solved

## Challenge Overview

FurFable was a veterinary telehealth application that allowed users to access consultation summaries for their pets.

The challenge description suggested that consultation summaries were accessible through simple links and hinted at a weakness in how the application determined which records a user could access.

## Investigation

After logging in, I explored the dashboard and identified my own pet's consultation record.

The consultation was accessible through a URL following this structure:

```text
/visits/14
```

The numeric identifier appeared to reference an individual consultation.

I suspected that changing this identifier might allow access to other consultation records.

## Exploitation

I modified the consultation ID in the URL.

For example:

```text
/visits/14
```

was changed to:

```text
/visits/12
```

The application returned a consultation belonging to another user.

I continued investigating the accessible records and identified consultation information associated with different pet owners.

I also tested the endpoint in an incognito browser session. Without authentication, the application redirected me to the login page.

This indicated that authentication was required, but authorization checks between individual consultation records were insufficient.

Eventually, I discovered the flag in a consultation record associated with Luna. The record contained a note referring to an owner portal recovery code.

## Vulnerability Identified

**Insecure Direct Object Reference (IDOR) — Broken Access Control**

The application allowed an authenticated user to access consultation records belonging to other users by modifying the record identifier in the URL.

Although authentication was enforced, the application did not properly verify whether the logged-in user was authorized to access each requested consultation.

This is an example of Broken Access Control and corresponds to the broader OWASP category of IDOR vulnerabilities.

## Recommended Mitigations

- Enforce server-side authorization checks for every requested record.
- Verify that the authenticated user owns or has permission to access the requested resource.
- Avoid relying on unpredictable identifiers as the sole security mechanism.
- Apply access-control checks consistently across all application endpoints.
- Implement appropriate logging and monitoring for unauthorized access attempts.

## Key Takeaways

This challenge demonstrated the difference between authentication and authorization.

Being logged in does not mean a user should have access to every resource within an application.

It also provided practical experience with URL parameter manipulation, access-control testing, and identifying IDOR vulnerabilities.


```
