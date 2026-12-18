# Security Policy & Responsible Disclosure

## Supported Endpoints
| Endpoint | Role |
| :--- | :--- |
| `https://xevqor.org` | Primary Production Gateway (Cloudflare Edge + `_headers`) |
| `https://xevqor.github.io` | GitHub Pages Auditable Source Mirror (Byte-Parity Only; No Custom HTTP Headers) |

## Threat-Model Boundaries
1. **Client-Side Execution vs. Edge Infrastructure:** All key derivation, encryption, hashing, and encoding run locally in browser memory via the W3C Web Crypto API (`window.crypto.subtle`). XEVQOR operates zero application servers, databases, or tracking cookies, and edge-level Web Analytics script injection is disabled so served assets match `SHA256SUMS.txt` raw byte-for-byte. Only standard HTTP connection metadata (client IP and diagnostic CDN headers like `NEL`/`Report-To`) occurs at the hosting network edge.
2. **Origin vs. Mirror HTTP Header Posture:** `https://xevqor.org` enforces full edge HTTP response headers (`CSP frame-ancestors 'none'`, `X-Frame-Options: DENY`, `HSTS Preload`, `COOP/COEP/CORP`, `Permissions-Policy`). GitHub Pages (`https://xevqor.github.io`) does not support custom HTTP headers and enforces isolation strictly via the in-document `<meta>` CSP (`default-src 'none'`, `connect-src 'none'`, pinned SHA-256 `script-src` & `style-src`); operational use belongs on `https://xevqor.org`.
3. **Point-in-Time Parity vs. Edge Compromise:** `SHA256SUMS.txt` and three-way byte comparisons attest integrity at the moment of verification rather than providing a continuous guarantee against a compromised CDN edge. Users requiring independent assurance should verify the `Ed25519`-signed Git tree offline against the public key pinned below before inspecting served assets.
4. **Passphrase, Keyfile & Brain Key Entropy:** `AES-256-GCM` paired with Hybrid `X25519` + `PBKDF2-SHA512` (1,200,000 / 3,000,000 iterations + `HKDF-SHA512` and optional `HMAC-SHA512` keyfile mixing in `/encrypt`) `PBKDF2-SHA512` (1,000,000 iterations + native `X25519` UKS + `HKDF-SHA512` in `/cipherlink`, `/nano`, `/nebula`, and `/stego`), `PBKDF2-HMAC-SHA-512` (3,000,000 iterations + `HKDF-SHA-512` in `/keypass` Slots A–D), and `PBKDF2-SHA256` (600,000 iterations in legacy `/nano` & `/cipherlink` V1 fallback, aligned with NIST SP 800-132) protect against casual brute force, but weak passphrases/Brain Keys remain vulnerable to offline GPU cracking if ciphertext or deterministic outputs are captured.
5. **Browser Runtime & Memory Model:** `WIPE SYSTEM` / `WIPE MEMORY` clears active DOM state, revokes `blob:` URLs, triggers best-effort 45s clipboard clearing, and zeroes (`TypedArray.fill(0)`) mutable plaintext chunks, KDF `masterBits`, keyfile digests, and streaming SHA-256 states. Immutable JS strings and native `CryptoKey` / `Blob` memory remain governed by the browser garbage collector.
6. **Parser Bounds Hardening:** Binary parsers (`/encrypt` `.XQR` Envelope-AEAD `XQR2` (`XQR!` legacy) 48B CRC-32 header (255B `RS(255,48)`), 368B 4-slot keyring, 16,412B manifest; `/stego` `XEVQOR88-V2` Pre-EOF containers & `XWD2` `2D-DCT + Hamming(7,4)` frames (`64 MB` decompression / `150 MB` carrier caps), `/nebula` zero-width streams) enforce strict header, offset, and metadata bounds checks prior to allocation and decryption.

## Verifying Build Reproducibility
```bash
sha256sum -c SHA256SUMS.txt
```

## Reporting a Vulnerability
Open a private security advisory at `https://github.com/xevqor/xevqor.github.io/security/advisories/new` or a public issue at `https://github.com/xevqor/xevqor.github.io/issues` with affected route, browser/OS version, and reproduction steps.

## Cryptographic Release Verification

All commits in `xevqor/xevqor.github.io` are signed with an Ed25519 SSH key (`gpg.format = ssh`). Verify release provenance offline without relying on GitHub UI badges:

```bash
echo 'xevqor@users.noreply.github.com namespaces="git" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIG2SwP3qJ6lV1fmE3l4a1v/Za0ulcueqDrCa7Fnh3pvT' > allowed_signers
git -c gpg.ssh.allowedSignersFile=allowed_signers verify-commit HEAD
```
