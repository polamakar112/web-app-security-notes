# A01: Broken Access Control

Status: explainer. Written from the OWASP Top 10 entry and my course material. No lab writeup in this file yet; when I write one up it goes in `labs/`.

## What it is

Access control is the part of an application that decides what a signed-in user is allowed to see and do. Broken access control is when that decision is missing, wrong, or only enforced in the browser, so a user can reach data or actions outside their permissions. OWASP ranks it first in the 2021 list, and notes that 94% of the applications tested for it had some form of the flaw.

The failure can be small and quiet. A page that shows only your own orders, but accepts any order id in the URL, is broken even though nothing looks wrong on screen.

## Why it happens

Access control tends to fail in the same handful of ways:

- **Deny by default is not followed.** Access is granted broadly and then narrowed in the interface, instead of being denied unless a rule allows it.
- **The check is only in the client.** The button is hidden, the menu entry is gone, but the server still answers the request when it arrives directly.
- **Identifiers are trusted.** The application reads an id from the request and returns the record it points at, without asking whether that record belongs to the session's user. This is the insecure direct object reference case.
- **Coverage is uneven.** GET is protected and POST, PUT and DELETE on the same API are not.
- **Privilege is assumed.** A normal user reaches an admin function, or an unauthenticated visitor reaches a page that only signed-in users should see, by requesting the URL directly.
- **Metadata is trusted.** A cookie, a hidden form field or a JSON Web Token carries a role and the server believes it, so editing it changes what the user can do.
- **Cross-origin sharing is too open.** A CORS policy that allows any origin lets another site's page call the API as the user.

## How it is prevented

Access control has to live in trusted server-side code, where the client cannot change it:

- Deny by default, except for resources that are genuinely public.
- Implement the check once, in one place, and reuse it everywhere.
- Enforce ownership on the record, not just on the route: the query itself should be scoped to the session's user.
- Enforce business limits in the domain model rather than in the interface.
- Turn off directory listing, and keep `.git` and backup files out of the web root.
- Log access control failures and alert on repeats.
- Rate limit API and controller access so automated probing is slower and noisier.
- Invalidate session identifiers on the server at logout, and keep stateless tokens short-lived.
- Test it: functional access control tests belong in the same suite as everything else.

## Example

OWASP's own example scenarios, which are worth reading in full on the page linked below, cover the two common shapes. In the first, an application takes an account number straight from the request parameter and looks it up, so changing `acct=notmyacct` in the URL returns somebody else's account. In the second, a user requests an admin URL directly and the server serves it because the page was never protected, only unlinked.

## Coursework

The topic is covered in my NTI Penetration Testing and Application Security course. A writeup of the lab, in my own words and with the requests I actually sent, will be added to `labs/` when I have done it.

## References

- OWASP Top 10 2021, A01 Broken Access Control: https://owasp.org/Top10/A01_2021-Broken_Access_Control/
- OWASP Cheat Sheet, Authorization: https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
- OWASP Proactive Controls, Enforce Access Controls: https://owasp.org/www-project-proactive-controls/v3/en/c7-enforce-access-controls
- OWASP Web Security Testing Guide, Authorization Testing: https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/05-Authorization_Testing/README
