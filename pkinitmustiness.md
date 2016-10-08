# Description

`PKINIT Mustiness` is the opposite of `PKINIT Freshness` (https://datatracker.ietf.org/doc/draft-ietf-kitten-pkinit-freshness).

It abuses the way Kerberos authenticates users with smartcard, by generating `AS-REQ` challenges for future usages... without needing access to the user secret in this future to decrypt `AS-REP`.

# Technical

1. Password/Key authentication
2. RSA Keypair authentication
3. RSA Keypair with Diffie-Hellman authentication

