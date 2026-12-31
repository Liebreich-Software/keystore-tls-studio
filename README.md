# Keystore & TLS Cert Studio

<p align="left">
  <img src="assets/icon-256x256.png" alt="Keystore &amp; TLS Cert Studio icon" width="72" height="72" />
</p>

**100% offline, zero-egress** X.509 certificate chain, PEM, DER, JKS (`0xFEEDFEED`), JCEKS, and PKCS#12 studio for **JetBrains IDEs (`2024.2–2026.3+`)**, **VS Code**, **Cursor**, **Windsurf**, and **VSCodium**.

- **Docs & Overview:** [liebreichsoftware.com/apps/keystore-tls-studio/](https://liebreichsoftware.com/apps/keystore-tls-studio/)
- **JetBrains Suite Hub:** [liebreichsoftware.com/apps/jetbrains/](https://liebreichsoftware.com/apps/jetbrains/)
- **Ed25519 Verification Key (JWKS):** [`/.well-known/jwks.json`](https://liebreichsoftware.com/.well-known/jwks.json) (`lb-ed25519-50b16adf70182856`)
- **Downloads:** [GitHub Releases v1.0.0](https://github.com/Liebreich-Software/keystore-tls-studio/releases/tag/v1.0.0) (`keystore-tls-studio-2027.1.0.zip`, `liebreich-keystore-tls-studio-1.0.0.vsix`, `SHA256SUMS.txt`)

![Non-destructive X.509 certificate chain viewer](assets/screenshot-1-chain.png)

## Free Core (Always Unlocked — Zero Account, Zero Telemetry)

- **Non-Destructive Editing:** Adds a side **Cert Inspector** tab (`PLACE_AFTER_DEFAULT_EDITOR` in JetBrains / side Webview in VS Code) so raw `.pem`, `.crt`, and `.cer` editing, `Find`, and `Save` stay 100% intact.
- **Binary Keystore Inspection:** Opens `.jks`, `.jceks`, `.p12`, `.pfx`, and `.der` files locally with RAM-only password handling (`char[]` / child `env:LKS_P12_PASS` — never CLI argv, disk, or logs).
- **Diagnostics & CLI Copy:** Expiry countdown (`<=30d` warning / `<=7d` high / expired critical), weak-crypto flags (`SHA-1`, `MD5`, `MD2`, `RSA < 2048`, self-signed leaf), SANs, EKUs, SHA-256 & SHA-1 fingerprints, and 1-click shell-quoted `openssl` / `keytool` commands.

![Repo-wide certificate expiry and weak-crypto scanner](assets/screenshot-2-expiry-weak.png)

## Team Pro (Offline License — Zero Cloud Phone-Home)

| Feature | JetBrains (`PLIEBREICHKSTR`, `optional="true"`) | VS Code & VSCodium (`.vsix`) |
|---|---|---|
| Repo-wide expiry & weak-crypto scanner | Included (with optional VCS pre-commit gate) | Included (symlink-jailed) |
| RSA / EC / Ed25519 cert ↔ private key match | Included (constant-time SPKI parity, wiped RAM) | Included (`try/finally` `keyBuf.fill(0)`) |
| Lossless `JKS <-> PKCS#12 <-> PEM` converter | Included (pure JDK 21 `KeyStore`) | — (use JetBrains or `keytool`) |
| Zero-secret SARIF 2.1.0 & JUnit XML CI export | Included | Included |

*JetBrains Marketplace pricing and any trial terms are configured strictly in the JetBrains Marketplace Vendor Portal (MoR: JetBrains s.r.o.). VS Code / VSCodium (`.vsix`) Team Pro unlocks offline via signed Ed25519 JWT.*

![SPKI key match, lossless converter, and SARIF 2.1.0 / JUnit XML CI export](assets/screenshot-3-match-ci.png)

## Runtime & Security Notes

- **Zero Network Egress:** Zero HTTP/HTTPS requests, zero analytics, zero third-party runtime dependencies.
- **JetBrains (`2027.1.0`):** Pure Java 21 (`IC-242` through `IU-263` verified compatible, `0` internal API usages, `9/9` JUnit tests).
- **VS Code / VSCodium (`.vsix`, `1.0.0`):** `.pem`, `.crt`, `.cer`, `.der`, and binary `.jks` parse natively in pure Node.js. Encrypted `.p12`/`.pfx` files use local `execFile("openssl")` (no shell, password via `env:LKS_P12_PASS`, automatic `-legacy` retry strictly on OpenSSL 3 legacy-provider errors). `.jceks` provides a safe shell-quoted `keytool` command.
- **Verify Downloads:**
  ```bash
  curl -fsSLO https://github.com/Liebreich-Software/keystore-tls-studio/releases/download/v1.0.0/keystore-tls-studio-2027.1.0.zip
  curl -fsSLO https://github.com/Liebreich-Software/keystore-tls-studio/releases/download/v1.0.0/liebreich-keystore-tls-studio-1.0.0.vsix
  curl -fsSLO https://github.com/Liebreich-Software/keystore-tls-studio/releases/download/v1.0.0/SHA256SUMS.txt
  sha256sum -c SHA256SUMS.txt
  ```

## Support & Security Reporting

See [SECURITY.md](SECURITY.md) and [PRIVACY_AND_SECURITY.md](PRIVACY_AND_SECURITY.md), or email `support@liebreichsoftware.com`.
