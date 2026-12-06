# A01: Broken Access Control

Status: draft, being filled from my NTI course notes.

## What it is

Access control decides who is allowed to do what. Broken access control is when the application lets a user reach something they should not, usually because the check is missing on the server and only hidden in the interface.

## Where it shows up

- changing an id in a URL or a request body and getting another user's record
- an admin page that is hidden in the menu but not protected on the server
- a request that the client blocks but the server accepts when sent directly
- forced browsing to a page that is not linked anywhere

## How I tested it in the lab

<!-- Write this in your own words from the NTI session. Which lab machine, which
     request, which tool (browser dev tools, Burp Suite, curl), what you changed,
     what came back. Screenshots or request/response pairs go in labs/. -->

## What I saw

<!-- Paste the request and response you actually got, trimmed. No credentials. -->

## The fix

<!-- What the server should have done: check the permission on every request,
     not just in the interface; use the session's own user id instead of an id
     taken from the request; deny by default. -->

## References

- OWASP Top 10 2021, A01 Broken Access Control: https://owasp.org/Top10/A01_2021-Broken_Access_Control/
