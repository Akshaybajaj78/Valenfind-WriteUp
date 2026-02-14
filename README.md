# Valenfind - My First CTF Challenge Writeup

This was my first CTF room writeup. I solved it by doing proper enumeration, identifying an LFI bug, and using leaked source code data to access the protected API.

## Recon

I started with:
- `nmap` for port scanning
- `gobuster` for endpoint and directory discovery

After that, I checked page source, requests, and basic web attack vectors like SQLi and command injection.

## Suspicious Target

After login, one profile stood out: **cupid**.
- It had around **1000 likes**
- Other profiles had much lower numbers

That looked intentional, so I focused my testing there.

## Finding the LFI

From request enumeration, I found paths like:
- `profile/cupid`
- `api/fetch/layout`

I tested path traversal on the fetch endpoint using:

```bash
../../../../etc/passwd
```

It worked, confirming a **Local File Inclusion (LFI)** vulnerability.

## Source Code and Secret Extraction

Using LFI, I kept enumerating files and found:

- `/opt/valenfind/app.py`

Inside `app.py`, I found:
- An internal API key
- Database-related details

## Getting the Flag

I altered the request by adding the required header:

```http
x-valentine-token: <api_key>
```

With the valid token, I could access the protected functionality and obtain the flag.

## What I Learned

- Enumeration is everything in web CTFs.
- Small anomalies (like an unusual profile) often reveal the attack path.
- LFI can quickly escalate to source disclosure and credential/token leakage.
- Request/packet inspection is critical during web exploitation.
