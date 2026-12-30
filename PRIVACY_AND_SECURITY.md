# Privacy & Security — Keystore & TLS Cert Studio

- **100% Offline, Zero Network Egress:** Zero HTTP/HTTPS requests, zero telemetry, zero analytics, zero cloud account required.
- **Zero npm Runtime Dependencies:** Built strictly on Node.js built-in modules (`crypto`, `fs`, `path`, `child_process.execFile` without shell).
- **Passwords & Private Keys Never Leave RAM:** Keystore passwords are passed strictly in child process environment variables or in-memory Buffers — never written to disk, never placed in CLI argv (`ps aux` safe), and never emitted inside SARIF/JUnit reports.
- **Non-Destructive `.pem`/`.crt`/`.cer` Support:** Never hijacks your raw text editor, `Find`, or `Save`.
- **Offline Ed25519 License Verification:** Pins the Liebreich Software public key (`lb-ed25519-50b16adf70182856` published at `https://liebreichsoftware.com/.well-known/jwks.json`). Contains zero private key material and never phones home.
- **No GPL Reuse:** 100% original implementation.
