# Security Policy

## Supported Versions

Security fixes are maintained on the latest `v0.2.x` release line and `main` branch of [`openface-ai/openface`](https://github.com/openface-ai/openface).

| Version | Supported |
| :--- | :--- |
| `v0.2.x` | Yes |
| `< v0.2.0` | Upgrade to latest release |

## Reporting a Vulnerability

**Please do not report security vulnerabilities in public GitHub issues or pull requests.**

Report vulnerabilities privately using GitHub's built-in **Private Vulnerability Reporting**:

- Open a private advisory at: `https://github.com/openface-ai/openface/security/advisories/new`

Please include:
1. A clear description of the vulnerability and affected component (`openface`, `openface-api`, `openface-seeder`, `hfproxy`, `install.sh`, `pkg/torrentpack`, etc.).
2. Minimal reproduction steps or proof-of-concept.
3. Expected security impact (e.g. path traversal, SSRF, hash bypass, auth bypass, DoS, credential leak).

### Response Targets
- **Initial acknowledgement:** within 72 hours.
- **Triage & fix plan:** within 7 days for high/critical issues.
- **Coordinated disclosure:** patches and release notes are published with SHA-256 verified release binaries once a fix is verified.

## In-Scope Security Guarantees

OpenFace treats the following properties as security-critical:
- **Cryptographic Integrity:** Canonical BEP-52 SHA-256 Merkle tree calculation, `.torrent` infohash verification, Ed25519 witness attestation verification, and SHA-256 verification in `openface pull`, `hfproxy`, `mirror-sync`, and `install.sh`.
- **Filesystem Containment:** Prevention of directory traversal, symlink escapes during untrusted torrent downloads, and unauthorized writes inside `~/.cache/huggingface/hub`.
- **Network & Auth Isolation:** Fail-closed admin/worker auth (`PATCH`/`DELETE`/`claim`), WebSeed open-redirect prevention (`/ws/` gated strictly to verified catalog entries), `HF_TOKEN` host-scoping (sent strictly to `huggingface.co` only), SSRF guards, and rate limiting.
- **Container & API Hardening:** Non-root execution (`UID 10001`), `no-new-privileges`, bounded request bodies/timeouts, and strict `Content-Security-Policy`.

## Out of Scope

- Third-party model weights, datasets, or pickle payloads hosted externally (OpenFace flags pickle files via static manifest inspection; users should always prefer `safetensors` and verify model trustworthiness).
- Autonomous third-party BitTorrent peers, DHT nodes, or independent community mirrors outside `openface.co`.
- Social engineering or volumetric DDoS testing against live `openface.co` infrastructure.
