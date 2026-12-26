# Simple & Secure Auth — v1
Live Demo: [https://simple-secure-auth.github.io/](https://simple-secure-auth.github.io/)
- Online server enforces rate limits (3 attempts) and clock checks against brute force.
- Master Password + 2FA #1 bind devices once and manage settings, then wipe from daily RAM.
- Daily 2FA #2 from an air-gapped phone (no SIM, no Wi-Fi, no Bluetooth) releases one login.
- Mode A stores service 2FA; Mode B keeps critical 2FA offline. Strict domain allowlist.
- Standard encrypted offline exports keep daily hardware disposable. MIT License.
