# Security & Privacy Policy

**Clove** is engineered to be **local-first and privacy-preserving** for shared classroom smart boards.

## Core Privacy Guarantees

- **Zero Cloud File Storage:** Teacher PDFs, videos, images, and annotations are stored exclusively on the smart board itself (local SQLite database and app storage).
- **Private Locker Encryption:** Files marked **Private Locker** are encrypted on disk with **AES-256-GCM** using a per-teacher random key dual-wrapped with Argon2id keys derived from the teacher's PIN and one-time 6-digit recovery code. Private Locker files are never exposed to phone/laptop remote links.
- **Session Isolation & Revocation:** Remote links and 6-digit laptop join codes are rate-limited, use a 10-minute sliding inactivity timeout, and are invalidated immediately when the teacher taps **Disconnect**, **Revoke**, or **Lock / Switch Teacher**.
- **Auto-Wiping Incognito Micro-Browser:** External web logins (e.g., Google Classroom) open inside an isolated incognito webview whose browsing data is wiped on close, lock, or teacher switch.
- **Guest Mode Isolation:** Guest Mode uses a temporary directory that is wiped on exit.
- **Offline-First Design:** All core classroom features operate on local Wi-Fi/hotspot with zero internet access and zero external CDN dependencies.

## Reporting a Security Vulnerability

If you discover a security issue in Clove, **please do not open a public GitHub issue** with exploit details.

Instead, contact the maintainer privately via GitHub (`@PPhantomuser`) or request a private disclosure channel through a non-sensitive issue titled `"Security contact request"`.

Please include:
1. A brief description of the issue and affected version/platform.
2. Steps to reproduce (without sharing any real student or faculty data).
3. Potential impact, if known.

We will acknowledge receipt and work on a fix promptly.
