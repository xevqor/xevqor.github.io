<div align="center">

# X E V Q O R

**Trust-No-One Client-Side Cryptography**  
*Client-Side Cryptographic Suite. Zero-Server Client-Side Architecture.*

[![Architecture](https://img.shields.io/badge/Architecture-Zero--Knowledge-0a0a0a?style=flat-square&labelColor=000000)]()
[![Execution](https://img.shields.io/badge/Execution-100%25_Client--Side-141414?style=flat-square&labelColor=000000)]()
[![Cryptography](https://img.shields.io/badge/Crypto-Web_Crypto_API-1a1a1a?style=flat-square&labelColor=000000)]()
[![Telemetry](https://img.shields.io/badge/Telemetry-Zero_Tracking-222222?style=flat-square&labelColor=000000)]()
[![Offline](https://img.shields.io/badge/Runtime-Offline_Capable-2b2b2b?style=flat-square&labelColor=000000)]()

</div>

---

## Official Gateway & Mirror Network

XEVQOR is deployed across independent edge networks serving the exact same static build (verifiable via `SHA256SUMS.txt`):

| Endpoint | Network / Role |
| :--- | :--- |
| **https://xevqor.org** | Primary Official Gateway (Cloudflare Edge + Strict `_headers`) |
| **https://xevqor.github.io** | GitHub Pages Auditable Source Mirror (Byte-Parity Only; No Custom HTTP Headers) |

---

## Core Architecture & Privacy Guarantee

> *"What you do here, stays here."*

* **100% Client-Side Execution:** Key derivation, encryption, hashing, forensic metadata sanitization, compression, and binary/Unicode payload encoding run locally in browser memory via the native **W3C Web Crypto API (`window.crypto.subtle`)**.
* **Zero Application & Edge Trackers:** No embedded analytics, cookies, external font CDNs, third-party QR APIs, or Cloudflare edge RUM script injection (disabled at the edge; strict `script-src` & `style-src` SHA-256 CSP maintained as defense-in-depth). Typography uses local system font stacks, and donation QR codes render locally via an embedded **Reed-Solomon SVG generator (`OfflineQR`)**.
* **Browser-Enforced CSP Lockdown:** Enforces `Content-Security-Policy` (`connect-src 'none'`, `form-action 'none'`, `object-src 'none'`) and `Referrer-Policy: no-referrer`, blocking outbound network calls at the browser engine level after initial load.
* **Zero Data Persistence:** No backend servers, no databases, and no `localStorage` credential retention. Inputs and keys stay strictly in volatile browser tab RAM.
* **Offline Capable (PWA):** Backed by a same-origin Service Worker (`sw.js`) caching static app-shell assets for air-gapped operation without caching user secrets or URL `#` fragments.

---

## Cryptographic Primitives & Audit Notes

* **Deterministic 4-Slot Key Derivation (`/keypass`):** Uses two-stage `PBKDF2-HMAC-SHA-512` (**3,000,000 iterations** over length-framed Brain Key + optional 3FA Secret Pepper with NFKC whitespace-stripped Identity Label salt) + counter-indexed `HKDF-SHA-512` (`xevqor.keypass/<slot>`) for 28-character Slot A (`slot-a`, 62-char alphanumeric) and Slot B (`slot-b`, 88-char mixed-symbol, both guaranteeing full character-class coverage within the first 12 chars), plus optional binary Keyfile (`1 B-64 MB` / minted `4,096 B` CSPRNG `SHA-512` under `xevqor.keypass.v2`), 3FA Secret Pepper, and suite-compatible RFC 7748 `X25519` keypairs (`xqrpk1_`/`xqrsk1_` via PKCS#8 DER wrapping, `x25519`) and modulo-unbiased non-trivial 6-digit PINs (`pin6`), paired with eye-masking, a live Brain Key entropy meter, 180-second idle/`bfcache` RAM purge, and best-effort 45-second clipboard overwrite.
* **Authenticated Encryption (`/encrypt`, `/stego`, `/nano`, `/cipherlink`, `/nebula`):** Uses `AES-256-GCM` with fresh 96-bit random IVs and 128-bit per-payload CSPRNG salts (Hybrid `X25519` ECDH + `PBKDF2-SHA512` 1,200,000 / 3,000,000 iterations + `HKDF-SHA512` + optional `HMAC-SHA512` keyfile mixing in `/encrypt`; `PBKDF2-SHA512` 1,000,000 iterations + native `X25519` UKS + `HKDF-SHA512` in `/cipherlink`, `/nano`, `/stego`, and `/nebula`; `PBKDF2-HMAC-SHA-512` 3,000,000 iterations + `HKDF-SHA-512` in `/keypass` Slots A–D; and `PBKDF2-SHA256` 600,000 iterations in legacy `/nano` & `/cipherlink` V1 fallback). Because `/cipherlink` is 100% stateless with no server database, decryption scrubs the URL fragment from the active session address bar (`history.replaceState`), while distributed copies remain the sender's responsibility.
* **Entropy Source (`/dice`):** Uses OS-level CSPRNG (`window.crypto.getRandomValues()`) with unbiased rejection sampling (`uint32 < 4294967292`) rather than `Math.random()`.
* **Service Worker (`sw.js`):** Same-origin `GET` cache handler (`xevqor-vault-v7-nebula`) caches same-origin HTTP 200 GET responses for offline availability (never caching URL # fragments or user secrets).

---

## Module Overview

| Module | Endpoint | Purpose |
| :--- | :--- | :--- |
| **KEYPASS** | `/keypass` | Deterministic 4-slot generator (`PBKDF2-HMAC-SHA-512` 3M + `HKDF-SHA-512` Slots A/B + optional Keyfile, RFC 7748 `X25519` keypairs, 6-digit PIN & 3FA Pepper). |
| **HASH** | `/hash` | 4 MB streaming `SHA-256/512/384/1` & `HMAC` engine, 2-file comparator, `SHA256SUMS.txt` verifier & forensic X-Ray. |
| **SCRUB** | `/scrub` | Forensic metadata inspector and fail-closed binary sanitizer for images, PDFs, Office archives, and media. |
| **CIPHERLINK** | `/cipherlink` | Stateless `XC2` URL-fragment (`#`) links with `X25519`/Hybrid, Dual-Vault (`:S1/:S2`), AAD TTL, Air-Gap QR & active address-bar scrubbing. |
| **NANO** | `/nano` | Adaptive `deflate-raw` / `RAW-OPT` text cipher (`XN2`) with `PBKDF2-SHA512` (1M), native `X25519` UKS, `HYBRID` mode, Dual-Vault (`:S1/:S2`), `COMPACT`/`ARMORED` output, air-gapped QR, and `.txt` export. |
| **NEBULA** | `/nebula` | Dual-engine text stego (`STEALTH-ZW` 3-bit ZW & `SPACE-4WAY` 2-bit space modulation) with `X25519` & Dual-Vault. |
| **ENCRYPT** | `/encrypt` | Streamed 10MB-chunked `.xqr` (`XQR2`) Envelope-AEAD vault (Hybrid `X25519` + `PBKDF2-SHA512` 1.2M/3.0M + `HKDF-SHA512` + `AES-256-GCM`) with Ed25519 Sealed Sender (`xqrsig1_`), Reed-Solomon `RS(255,223)` ECC, 4-slot keyring (two-tier `SLOT RE-KEY` & `FULL RE-KEY`), 0-byte keyfile guard, O(1) RAM seek, 1MB-aligned hidden volume (cross-mode `PROBE HIDDEN`), automatic padding shields (64 KB compressed / 1 MB decoy), and ephemeral RAM sandbox. |
| **STEGO** | `/stego` | Dual-engine steganography (`XEVQOR88-V2`): Pre-EOF structural container & `1280px` `2D-DCT+ECC` WA-Photo vault. |
| **DICE** | `/dice` | Multifunctional unbiased 3D CSPRNG dice (faces, sum, mean, Shannon entropy bits & roll history). |
| **QR** | `/qr` | Offline ISO/IEC 18004 QR generator with GF(256) Reed-Solomon parity, center logo overlay & PNG/SVG export. |

---

## How to Verify & Self-Host

1. **Audit Zero Network Traffic & CSP:** Open DevTools (`F12` -> **Network**) while operating any utility—including the **Support Xevqor** QR modal—to verify zero outbound requests and `connect-src 'none'`.
2. **Verify Origin-to-Mirror Parity:**

       curl -fsSL -A "Mozilla/5.0" https://xevqor.github.io | sha256sum
       sha256sum -c SHA256SUMS.txt  # run inside cloned repo (26 files tracked in manifest, incl. edge-only _headers)

   *(All public assets listed in `SHA256SUMS.txt` served from `https://xevqor.org` and `https://xevqor.github.io` match raw byte-for-byte with no edge HTML script injection.)*

3. **Test Air-Gapped Offline Execution:** Load `https://xevqor.org` once, enable **Airplane Mode**, and run any of the 10 tools via Service Worker cache.
4. **Clone & Self-Host:** `git clone https://github.com/xevqor/xevqor.github.io.git && cd xevqor.github.io` and serve via any static HTTP server (`python3 -m http.server`).

---

## Independent Public Security & Privacy Audits

Live production (`https://xevqor.org/`) verified across independent public security, malware, TLS, and network-telemetry scanners:

| Audit Platform | Verified Result | Permanent Public Report |
| :--- | :--- | :--- |
| **Mozilla HTTP Observatory** | **Grade A+ (`140/100` — `12/12` Tests Passed)**, SHA-256 CSP, 0 Cookies | [View Live Report](https://developer.mozilla.org/en-US/observatory/analyze?host=xevqor.org) |
| **Security Headers (Snyk)** | **Grade A+** — All 6 HTTP security headers active, 0 warnings | [View Live Report](https://securityheaders.com/?q=https%3A%2F%2Fxevqor.org%2F&followRedirects=on) |
| **urlscan.io (Public Sandbox)** | **1 Domain (`xevqor.org`), 2 Requests, 0 Cookies, 100% HTTPS** | [View Live Report](https://urlscan.io/result/01a211a2-3ec2-7023-9ccc-b3d85a2c6007/) |
| **VirusTotal Threat Intel** | **0 Malicious Flags** across global security vendors | [View Live Report](https://www.virustotal.com/gui/url/15d26cd0f18520bfc5b8e5c9b03983fc85ee717d83e98aa7c2510f8f5e28adbd) |
| **Qualys SSL Labs** | Cloudflare Edge TLS 1.3 & 2-Year HSTS Preload | [View Live Report](https://www.ssllabs.com/ssltest/analyze.html?d=xevqor.org) |

---

## Honest Threat-Model & Technical Boundaries

To maintain strict cryptographic transparency, **XEVQOR** explicitly defines what each client-side utility guarantees and where platform or physical boundaries apply:

### Hosting Perimeter & Zero-Persistence Scope
- **Cloudflare Edge (`https://xevqor.org/`) vs. GitHub Mirror (`https://xevqor.github.io/`):** Both serve bit-identical static files (`SHA256SUMS.txt`). Production enforces strict HTTP response headers via `_headers` (**CSP Level 3 SHA-256 `script-src` & `style-src` hashes**, `COOP: same-origin`, `COEP: require-corp`, `CORP: same-origin`, `HSTS Preload`, `X-Frame-Options: DENY`), whereas GitHub Pages cannot emit custom HTTP response headers (`X-Frame-Options`, `frame-ancestors`, `HSTS`, `COOP`, `COEP`, `Permissions-Policy`) and relies solely on the in-document `<meta>` CSP (`default-src 'none'`, `base-uri 'none'`, `connect-src 'none'`, pinned SHA-256 `script-src` & `style-src`). Use `xevqor.github.io` to audit raw source/byte parity and `https://xevqor.org` for hardened operational sessions.
- **Zero User-Data Persistence:** No passphrases, files, or messages are ever transmitted to a server or written to cookies, `localStorage`, or `IndexedDB`. The Service Worker (`sw.js`) caches same-origin HTTP 200 GET responses for offline availability and never caches user inputs or URL `#` fragments.
- **Passphrase Responsibility:** Modules use **Hybrid X25519 + PBKDF2-SHA512 (1,200,000 / 3,000,000 iterations) + HKDF-SHA512** (`/encrypt`), **PBKDF2-HMAC-SHA-512 (3,000,000 iterations) + HKDF-SHA512** (`/keypass`), or **PBKDF2-SHA512 (1,000,000 iterations) + X25519 UKS + HKDF-SHA512** (`/cipherlink`, `/nano`, `/nebula`, `/stego`) paired with **AES-256-GCM**. High iteration counts resist casual brute force, but weak or dictionary passphrases/Brain Keys remain vulnerable to offline GPU cracking if ciphertext or derived outputs are captured.
- **Client Environment & Extension Boundary:** Client-side execution in tab RAM assumes an uncompromised operating system and browser profile; malicious browser extensions, compromised OS kernels, or keyloggers on the user's device remain outside the browser sandbox's control.

### Per-Module Cryptographic Boundaries

| Route | Module | Honest Technical Definition & Operational Boundary |
| :--- | :--- | :--- |
| `/encrypt/` | **Encrypt (`.XQR` `XQR2` Envelope-AEAD)** | Streams single files, folder bundles, or raw text in **10 MB chunks** using **AES-256-GCM** (Hybrid `X25519` UKS + `PBKDF2-SHA512` 1.2M/3.0M + `HKDF-SHA512` + optional `HMAC-SHA512` keyfile + optional **Ed25519 Sealed Sender** `xqrsig1_`), authenticating a CRC-32 48B header (255B `RS(255,48)` with ECC), 368B 4-slot keyring (`432B` RS-ECC; unwrap self-tested `SLOT RE-KEY` & `FULL RE-KEY & ROTATE FEK`), 16,412B encrypted metadata (`18,780B` RS-ECC) + Trusted Signer Pubkey verifier, fail-closed 0-byte keyfile rejection, unlimited streaming `DEFLATE-RAW` (64 KB smart auto-skip), optional 256-way interleaved `RS(255,223)` self-healing ECC, chunk order, EOF, and NIST SHA-256 parity. Supports O(1) RAM View/Seek (auto-omits index >`15,358B`), Slow-KDF gesture retry cache, `2 GB`/entry ZIP export, 1MB-aligned hidden/decoy volumes (`MATCH OUTER AUTH` & cross-mode `PROBE HIDDEN`), automatic padding shields (64 KB compressed / 1 MB hidden decoy) + bucket padding (`1-100 MB`), `.sha256.txt` receipts, and Ephemeral RAM Sandbox (`256 MB` single-file cap; `512 MB` mobile Blob cap). |
| `/cipherlink/` | **Cipherlink** | **Stateless `XC2` URL-Fragment Cipher (`deflate-raw` + `PBKDF2-SHA512` 1M + `X25519` UKS + `AES-256-GCM`).** Supports `PASSKEY` / `X25519` / `HYBRID`, Dual-Vault (`:S1/:S2`) plausible deniability, AAD-bound TTL (`15M`/`1H`/`24H`), air-gapped QR, 30s clipboard auto-wipe, and `history.replaceState` address-bar scrubbing. **Does not delete messages remotely**—copies in chat logs, clipboards, or screenshots persist. |
| `/stego/` | **Stego** | **Dual-Engine Steganography (`XEVQOR88-V2` + `AES-256-GCM`).** Combines format-aware **Pre-EOF Structural Container** injection (PNG `xqRv` chunk, JPEG multi-segment `APP12`, PDF `%XQR88:` comment, or raw tail append up to `50 MB` payload / `150 MB` carrier for document/file transit) with a **WA-Photo `1280px` `2D-DCT + Hamming(7,4) ECC`** engine (`Q68+1024PX` self-test) engineered to survive lossy WhatsApp photo & Status re-compression. Secured with `PBKDF2-SHA512` (1M), native `X25519` (UKS), `HKDF-SHA512`, Dual-Vault plausible deniability (`:S1/:S2`), pre-injection `AUTO-SCRUB` metadata stripping, forensic `AUDIT` inspector, and 45s clipboard auto-clear. |
| `/nebula/` | **Nebula** | **Dual-Engine Text Steganography (`STEALTH-ZW` & `SPACE-4WAY`).** Encodes `X2` binary packets (`PBKDF2-SHA512` 1M, native `X25519` UKS, `HYBRID`, Dual-Vault `:S1/:S2`) via 3-bit dispersed zero-width symbols across safe inter-word gaps (WhatsApp-safe `<= 600` chars) or 2-bit zero-width-free Unicode space modulation (`U+0020/00A0/2009/202F`), plus `AUDIT / ANTI-CANARY`. |
| `/nano/` | **Nano** | Adaptive `deflate-raw` / `RAW-OPT` text cipher (`XN2`) with `PBKDF2-SHA512` (1M), native `X25519` UKS, `HYBRID`, Dual-Vault (`:S1/:S2`), `COMPACT`/`ARMORED`, air-gapped QR, and `.txt` export. |
| `/keypass/` | **Keypass** | Deterministic 4-slot engine: `PBKDF2-HMAC-SHA-512` (3M) + `HKDF-SHA-512` for **Slot A** (`xevqor.keypass/slot-a`, 28-char alphanumeric) and **Slot B** (`xevqor.keypass/slot-b`, 28-char mixed-symbol), plus optional binary Keyfile (`xevqor.keypass.v2`), RFC 7748 `X25519` keypairs (`xqrpk1_`/`xqrsk1_`, `xevqor.keypass/x25519`), modulo-unbiased non-trivial 6-digit PINs (`xevqor.keypass/pin6`), and optional 3FA Secret Pepper. 180s idle/`bfcache` purge & best-effort 45s clipboard overwrite. |
| `/hash/` | **Hash** | 4 MB streaming **SHA-256/512/384/1** & **HMAC** engine, 2-file comparator, batch `SHA256SUMS.txt` verifier & read-only forensic X-Ray. |
| `/scrub/` | **SCRUB** | **Fail-Closed Forensic Metadata Sanitizer.** Strips EXIF/GPS/XMP, PNG ancillary chunks, PDF `/Info` & `/Metadata`, Office/ZIP `docProps` & timestamps, MP4 `udta`/`meta`, and ID3 tags in tab RAM (plus optional Canvas pixel re-encode for single-frame images). Rejects encrypted/password-protected containers and does not remove visual watermarks or document body text. |
| `/dice/` | **Dice** | Unbiased CSPRNG (`crypto.getRandomValues` with rejection sampling `uint32 < 4294967292`). |
| `/qr/` | **QR** | Pure client-side ISO/IEC 18004 matrix encoder with GF(256) Reed-Solomon parity (`L`/`M`/`Q`/`H`), optional local logo overlay, and `connect-src 'none'` isolation. |

---

## Scope of External Scans & Memory Model
* **Perimeter Scans vs. Cryptographic Audit:** External scanners (SecurityHeaders, Mozilla Observatory, SSL Labs, urlscan.io, VirusTotal) verify HTTP response headers, TLS configuration, network isolation (`connect-src 'none'`), and domain reputation. Cryptographic primitives and zero-backend execution are verifiable directly via the open-source code in this repository and `SHA256SUMS.txt`.
* **Hosting, Edge Headers & Bitwise Integrity:** Zero application backend, database, or tracking cookies. Static files are served via Cloudflare Pages / GitHub Pages with edge Web Analytics RUM injection disabled—so served HTML matches `SHA256SUMS.txt` raw byte-for-byte—while standard CDN edge headers (`NEL`, `Report-To`) apply strictly to network diagnostics and `script-src`/`style-src` SHA-256 CSP enforces defense-in-depth.
* **Workspace Reset, Buffer Zeroization & Browser Memory Floor:** `WIPE SYSTEM` clears DOM state, revokes `blob:` URLs, aborts streams, and zeroes (`TypedArray.fill(0)`) mutable plaintext chunks, keyfile digests, KDF master bits, and streaming SHA-256 states. Immutable JS strings and native `CryptoKey` / `Blob` allocations remain governed by the browser garbage collector.
* **Style Directive (`style-src` SHA-256 Hash-Pinned):** All 11 routes lock both `script-src` and `style-src` to SHA-256 hashes without `'unsafe-inline'` or `'self'`, plus `Cross-Origin-Resource-Policy: same-origin`.
* **Vulnerability Disclosure Policy:** Security researchers can review disclosure guidelines, cryptographic standards alignment (`NIST SP 800-132`, `OWASP ASVS`), and reproducible build verification in [`SECURITY.md`](SECURITY.md).

---

## Cryptographic Commit Verification
Every release commit is signed offline with `ssh-ed25519`. Verify the repository tree independently using the public key published in `SECURITY.md`:

```bash
grep -o "xevqor@users.noreply.github.com namespaces=\"git\" ssh-ed25519 [A-Za-z0-9+/=]*" SECURITY.md > /tmp/xevqor_signers
git -c gpg.ssh.allowedSignersFile=/tmp/xevqor_signers verify-commit HEAD
```

---

## License
Licensed under the **MIT License**.

<div align="center">
  <br>
  <i>Open-source Web Crypto utilities executed locally in browser memory. Auditable source and SHA-256 manifests.</i>
</div>
