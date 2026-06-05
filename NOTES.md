# Passkey-based client-side encryption — handoff notes

## What's here
- `passkey-encrypt.html` — browser demo: register a passkey, derive an AES-GCM key via the WebAuthn PRF extension, encrypt/decrypt a file. Pick a file → Encrypt produces a `<name>.enc` download; pick an `.enc` file → Decrypt produces the original.

## How to run
```
cd ~/code/p/encrypt
python3 -m http.server
# open http://localhost:8000/passkey-encrypt.html
```
WebAuthn requires a secure context — `localhost` or HTTPS, not `file://`.

## Design decisions (and rejected alternatives)

- **Hash of the file as the key** — rejected. Circular (need plaintext to derive key), and leaks via convergent encryption (guessed plaintext can be verified, identical files produce identical ciphertexts).
- **Use the passkey private key directly** — not possible. Passkeys are signing credentials; the private key never leaves the authenticator, and WebAuthn signatures are non-deterministic so they can't seed a symmetric key.
- **Store the AES key as credential metadata alongside the passkey** — not possible. Password managers don't expose a writable metadata slot on a passkey from JS.
- **WebAuthn PRF extension (`hmac-secret`)** — chosen. Authenticator computes `HMAC(secret-inside-authenticator, salt)` and returns 32 deterministic bytes. Same passkey + same salt → same key, every time, on every synced device. Key never touches a server.

## Current shape
- Fixed salt: `"my-app:file-encryption:v1"` (in cleartext is fine — salt isn't secret).
- PRF output used directly as raw AES-GCM 256 key (acceptable for a demo).
- One credential at a time; ID kept in `localStorage.credId`.
- File format: `[12-byte IV][AES-GCM ciphertext]`. No filename or version header embedded — relies on the `.enc` filename convention.
- In-memory key cache + "Lock" button: first encrypt/decrypt prompts for the passkey, subsequent calls reuse the cached `CryptoKey` until Lock is clicked or the page reloads.

## Threat model notes
- The `CryptoKey` is imported with `extractable: false`. The raw key bytes can't be exfiltrated even by malicious same-origin JS.
- BUT: same-origin JS (XSS, compromised third-party script) can still **use** the cached key — call `crypto.subtle.decrypt(...)` on any ciphertext it can reach, hook event handlers and exfiltrate plaintext, etc.
- So `extractable: false` protects key *portability*, not key *use*. The defenses that matter for "use" are the usual web ones: strict CSP, no inline third-party scripts, SRI, dependency hygiene.
- The cache trades security for UX (one prompt instead of N). Lock button + page reload both clear it.

## Storage / sync design (chosen: R2 via a Worker)

Constraint: **one file per user/passkey** — no manifest, no list, no accounts needed from the user's perspective.

Pattern: a Cloudflare Worker in front of an R2 bucket, gated by WebAuthn signatures so the bucket isn't open to arbitrary writes.

- Worker maintains a tiny KV table: `credentialId → { publicKey, r2Key }`.
- Endpoints:
  - `POST /register` — client creates a new passkey, sends `credId + publicKey`. Worker stores it and assigns a random `r2Key`. Done once per user. **Gate this with an invite-code env var or allowlist** — otherwise random people can register and write.
  - `PUT /file` — client sends a signed WebAuthn assertion + ciphertext. Worker verifies the signature against the stored public key, then writes to R2 at the stored `r2Key`.
  - `GET /file` — same auth flow, reads instead.
- Worker never sees plaintext, never sees the passkey, never sees who you are. Just opaque blobs at opaque keys.
- Because the worker stores the `r2Key` server-side, the client only needs PRF for the encryption key — no second salt needed for a file ID.

### Rejected storage designs
- **Open R2 + Worker as dumb proxy** — anyone can fill the bucket with garbage. Rate limits and Turnstile help, but a determined attacker still gets through.
- **Capability URLs (Firefox Send style)** — works fine but client has to remember the random file ID, and switching devices loses access.
- **PRF-derived file ID with no server auth** — elegant for multi-file/cross-device, but with only one file per user, the WebAuthn-gated worker is simpler and also stops arbitrary writes.
- **Public keys as identity, no KV table** — would mean anyone could register, which is the problem we're trying to avoid.

## Known follow-ups
- **HKDF-wrap the PRF output** before using as an AES key, so the same passkey can derive multiple distinct keys from one PRF call by varying the HKDF `info`. Not needed for single-file design but cheap to add.
- **Fallback for authenticators without PRF** — check `ext.prf?.enabled` after `create()`. If false, fall back to (a) password-derived key via PBKDF2/Argon2, or (b) refuse and prompt the user to switch authenticators. Older Safari and some hardware keys lack PRF.
- **Worker implementation** — not built yet. Needs: KV namespace binding, R2 bucket binding, WebAuthn signature verification (no native API — pull in a small lib like `@simplewebauthn/server` or hand-roll the COSE/ES256/RS256 verify).
- **Embed original filename in the ciphertext** if you want renames of the `.enc` file to be safe. Current format is just `IV || ciphertext`.

## Browser/authenticator support for PRF (as of mid-2026)
- Chrome/Edge: yes
- Safari 18+ / iOS 18+ (iCloud Keychain passkeys): yes
- 1Password, Bitwarden: recent versions yes
- Older Safari, older hardware keys: no — needs fallback

## Useful refs
- WebAuthn PRF extension: https://w3c.github.io/webauthn/#prf-extension
- CTAP `hmac-secret` (what PRF wraps): https://fidoalliance.org/specs/fido-v2.1-ps-20210615/fido-client-to-authenticator-protocol-v2.1-ps-errata-20220621.html#sctn-hmac-secret-extension
- Cloudflare R2 + Workers: https://developers.cloudflare.com/r2/api/workers/workers-api-usage/
- `@simplewebauthn/server`: https://simplewebauthn.dev/docs/packages/server
