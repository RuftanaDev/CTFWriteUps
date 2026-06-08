# Säkerhet-SM CTF Writeup

## Information
**Challenge:** Head, shoulders, knees and toes
**Platform**: Säkerhet-SM
**Konto:** ZeroCool
**Date:** 2026-03-13
**Time started:** 23:22

---

## Challenge Description
Inspect element is no longer enough, now you have search further!

---

## Steps

1. I opened the challenge website:

http://ssmarkiv.ctfchall.se:40052

2. Using browser developer tools (Inspect Element), I found a partial flag embedded in the HTML along with a hint suggesting to check headers.

3. I then navigated to the Network tab in DevTools and inspected the HTTP requests.

4. One of the requests returned an audio file. Inspecting its HTTP response headers, I found additional data containing the remaining part of the flag.

5. Combining both parts revealed the full flag.

---

## Flag

SSM{header_shoulderer_kneer_t0e3r}

