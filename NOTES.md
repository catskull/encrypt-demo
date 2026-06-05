# Passkey-based client-side encryption — handoff notes

## What's here
- `passkey-encrypt.html` — minimal browser demo: register a passkey, derive an AES-GCM key via the WebAuthn PRF extension, encrypt/decrypt a string. Ciphertext + IV stored in `localStorage` for the demo.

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

## Known follow-ups
- **HKDF-wrap the PRF output** before using as an AES key, so the same passkey can derive multiple distinct keys (per file, per context) from one PRF call by varying the HKDF `info`.
- **Per-file salt** — if you want unique keys per file, vary the PRF `eval.first` salt per file (e.g., a random salt stored with the ciphertext). Same passkey, different file → different key.
- **Fallback for authenticators without PRF** — check `ext.prf?.enabled` after `create()`. If false, fall back to either (a) password-derived key via PBKDF2/Argon2, or (b) refuse and prompt the user to use a PRF-capable authenticator. Older Safari and some hardware keys lack PRF.
- **Real file encryption** — current demo encrypts a string from an `<input>`. For files, swap to `<input type="file">` + `File.arrayBuffer()` for input, and `Blob` + download link for output.
- **Don't store ciphertext in localStorage in production** — fine for demo, but use IndexedDB or download/upload for real files.

## Browser/authenticator support for PRF (as of mid-2026)
- Chrome/Edge: yes
- Safari 18+ / iOS 18+ (iCloud Keychain passkeys): yes
- 1Password, Bitwarden: recent versions yes
- Older Safari, older hardware keys: no — needs fallback

## Useful refs
- WebAuthn PRF extension: https://w3c.github.io/webauthn/#prf-extension
- CTAP `hmac-secret` (what PRF wraps): https://fidoalliance.org/specs/fido-v2.1-ps-20210615/fido-client-to-authenticator-protocol-v2.1-ps-errata-20220621.html#sctn-hmac-secret-extension
