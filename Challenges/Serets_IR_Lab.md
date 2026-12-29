# Secrets – Incident Response Lab

*Secrets – Incident Response Lab* is an incident response challenge focused on *analyzing JSON Web Tokens (JWT), decoding Base64 payloads, brute-forcing weak signing keys with Hashcat, and forging signed tokens*.

## Setup

Extracted the challenge files containing the token string (`token.txt`) and used *Base64 decoding*, *Hashcat*, and a JWT encoder/decoder to investigate and manipulate the token.

## Challenge Walkthrough

## 1. Can you identify the name of the token?

- *Answer:* `JWT` *(JSON Web Token)*
- *How I solved it:* Inspected the token format inside the provided file—three dot-separated Base64-encoded strings—and decoded the header to confirm it is a JSON Web Token (`JWT`).
<img width="914" height="130" alt="image" src="https://github.com/user-attachments/assets/8bd9ea29-d117-4dec-a8cd-1ce30fe88788" />

## 2. What is the structure of this token?

- *Answer:* `Header.Payload.Signature`
- *How I solved it:* Identified the standard three-part JWT structure separated by dots (`.`).

## 3. What is the hint you found from this token?

- *Answer:* `_4_Eyes`
- *How I solved it:* Removed the dots (`.`) from the JWT string—since dots are not valid Base64 characters—and passed the string to `base64 --decode` to read the payload and uncover the hint.
<img width="918" height="159" alt="image" src="https://github.com/user-attachments/assets/a2bdb963-0b3b-4e62-98b0-30c354ceb51a" />

## 4. What is the Secret?

- *Answer:* `bT!0`
- *How I solved it:* Used *Hashcat* to brute-force the weak 4-character signing key with the following command:

```bash
hashcat -m 16500 token.txt -a 3 '?a?a?a?a'
```
<img width="875" height="263" alt="image" src="https://github.com/user-attachments/assets/9cf0c037-89a9-499f-8aaf-63d2fcbfaa18" />

## 5. Can you generate a new verified signature ticket with a low privilege?

- *Answer:* `eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJmbGFnIjoiQlRMe180X0V5ZXN9IiwiaWF0Ijo5MDAwMDAwMCwibmFtZSI6IkdyZWF0RXhwIiwiYWRtaW4iOmZhbHNlfQ.nMXNFvttCvtDcpswOQA8u_LpURwv6ZrCJ-ftIXegtX4`
- *How I solved it:* Using the cracked secret (`bT!0`), modified the payload claim to set `"admin": false` and signed the updated token to generate a valid low-privilege JWT.
<img width="1229" height="535" alt="image" src="https://github.com/user-attachments/assets/70f6c4fc-d2a5-4c22-a211-4af0ad1cb7b7" />

## Conclusion

The challenge involved analyzing a `JWT` (`Header.Payload.Signature`), decoding its payload to uncover the hint (`_4_Eyes`), and brute-forcing its weak 4-character HMAC signing key (`bT!0`) using Hashcat mode `16500`. With the recovered secret, a new verified low-privilege token was forged with `"admin": false`.

## Remediation

Always sign JWTs using strong, high-entropy secrets (or asymmetric algorithms like `RS256`/`ES256`) to prevent offline brute-force attacks. Never store sensitive data or hints inside Base64-encoded JWT payloads, enforce strict token expiration, and regularly rotate signing keys.
