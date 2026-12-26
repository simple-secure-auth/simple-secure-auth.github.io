# Simple & Secure Auth (TOTP-First Vault Architecture)

**Live Interactive Prototype:** [https://simple-secure-auth.github.io](https://simple-secure-auth.github.io)

## Overview

Modern password managers force users into a false dichotomy:
* **Convenient but exposed:** Keeping the vault unlocked in memory via a short local PIN or biometrics on the same device used for daily browsing.
* **Secure but exhausting:** Logging out after every session and forcing the user to repeatedly type a long, complex master password just to check an account.

Meanwhile, **Passkeys** reduce typing friction, but often lock users into proprietary cloud ecosystems (Apple, Google, Microsoft) and make true offline backups confusing for everyday users.

**Simple & Secure Auth** proposes an open, practical alternative designed for existing password managers (such as Bitwarden, Vaultwarden, or KeePassXC): **one-time master password provisioning combined with per-login external 2FA authorization, strict domain anti-phishing checks, and portable offline backups.**

---

## Core Architecture

### Authentication Flow

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Browser as Browser Extension
    participant Vault as Vault Server / Enclave
    participant Offline as Air-Gapped TOTP Phone

    Note over Browser,Vault: One-time setup completed (Master Password wiped from RAM)
    User->>Browser: Visits target site (e.g., https://social-example.com)
    Browser->>Vault: Requests credentials + sends exact canonical URL
    Vault->>Vault: Validates URL against strict allowlist
    alt Domain Mismatch (Phishing)
        Vault--xBrowser: Rejects request immediately (Blocks autofill)
    else Domain Verified
        Vault-->>Browser: Prompts for Daily TOTP (#2)
        User->>Offline: Reads 6-digit Daily TOTP (#2)
        User->>Browser: Enters Daily TOTP (#2)
        Browser->>Vault: Submits TOTP (#2)
        Vault->>Vault: Verifies rate limit (max 3) & TOTP
        Vault-->>Browser: Releases single credential set
        Browser->>Browser: Autofills & wipes secret from RAM immediately
    end
```

### 1. One-Time Master Password Provisioning
* The user sets a strong, high-entropy **Master Password** used **only** to encrypt offline backups, authorize a new device during initial setup, and manage vault settings.
* Once a device is bound, the master password is wiped from local memory and is **never requested again** for daily logins.

### 2. Per-Login External 2FA Authorization
* Instead of keeping an unlocked vault sitting in RAM, every new login request to a third-party service requires a fresh **6-digit TOTP code** (**Vault Daily 2FA #2**) from an isolated external device (e.g., an old offline smartphone with no SIM card, Wi-Fi, or Bluetooth).
* The server/enclave enforces rate limits, validates the TOTP code, and releases only the specific credential needed for that single transaction, clearing it from memory immediately after autofill.

### 3. Hybrid Security Modes (Per-Account Choice)
Users can tailor security per service based on criticality:

| Feature | Mode A: Everyday Convenience | Mode B: High-Security Isolation |
| :--- | :--- | :--- |
| **Target Accounts** | Social media, forums, low-risk apps | Primary email, banking, code repositories |
| **Vault Stores** | Username + Password + Service 2FA | Username + Password **only** |
| **Offline Phone Stores** | Vault 2FA (**#1 Setup** + **#2 Daily**) | Vault 2FA (**#1 Setup** + **#2 Daily**) + Service 2FA |
| **Login Steps** | 1 TOTP code (Vault #2) | 2 TOTP codes (Vault #2 + Service 2FA) |
| **Offline Backup** | Single encrypted archive | Service 2FA seeds remain physically separated |

### 4. Strict Anti-Phishing Validation
* Before requesting a TOTP code or releasing any credential, the vault server/client verifies the canonical domain against an exact allowlist.
* Lookalike domains (e.g., `https://s0cial-example.com` or `https://mail-examp1e.com`) are rejected immediately before any secret leaves the vault.

### 5. Hardware Independence & Offline Backups
* Daily devices (PCs, smartphones) and the offline TOTP phone are treated as **disposable terminals**, not backups.
* Full recovery relies on a portable, user-controlled **encrypted offline backup** free from vendor lock-in.

---

## Threat Model & Scope

### Mitigated Threats
* **Memory Scraping / Cold Boot Attacks:** Because the entire vault is never decrypted in local RAM, malware dumping browser memory only risks the single credential actively being autofilled.
* **Lookalike Phishing Domains:** Cryptographic/exact domain matching blocks credential release before the user is even prompted for a TOTP code.
* **Remote Vault Compromise / Brute Force:** Even if an attacker obtains the bound session token, per-login server-side rate limiting (3 attempts) prevents guessing the physical air-gapped TOTP.
* **Device Loss or Hardware Failure:** Losing the daily laptop or the offline phone compromises neither recovery nor availability, thanks to portable encrypted exports.

### Out of Scope
* **Active Session Hijacking / Real-Time MitM:** If the daily machine is actively infected with an infostealer that hooks DOM inputs or steals post-login session cookies, the active session for that specific service remains vulnerable.
* **Physical Compromise of Both Devices:** Simultaneous physical theft of the unlocked daily terminal and the offline TOTP device.

---

## Try the Prototype & Local Setup

Open the live simulation at **[https://simple-secure-auth.github.io](https://simple-secure-auth.github.io)** to test:
1. One-time device binding with a strong master password and **Vault Setup 2FA #1**.
2. Automatic blocking of simulated phishing domains.
3. The difference between **Mode A** (Social App) and **Mode B** (Mail Site) using the built-in offline TOTP phone simulator.

### Running Locally
Since the prototype is built with zero external build dependencies, you can inspect and run it locally in seconds:

```bash
git clone https://github.com/simple-secure-auth/simple-secure-auth.github.io
cd simple-secure-auth.github.io
# Open index.html directly in your browser or serve via Python:
python3 -m http.server 8080
```

## Technical Summary (TL;DR)

- **Brute-Force Protection:** Online server enforces strict rate limits (3 attempts) and clock checks.
- **Zero Daily Master Exposure:** Master Password + **2FA #1** bind devices once and manage settings, then wipe from daily RAM.
- **Per-Login Release:** Daily **2FA #2** from an air-gapped phone (no SIM, no Wi-Fi, no Bluetooth) authorizes one login at a time.
- **Flexible Isolation:** Mode A stores service 2FA in the vault; Mode B keeps critical service 2FA offline alongside a strict domain allowlist.
- **Portable Recovery:** Standard encrypted offline exports keep daily hardware completely disposable.

## License

This specification and prototype are released under the [MIT License](LICENSE).
