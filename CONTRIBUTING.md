# Contributing to OpenFace

Thank you for helping keep open-source AI permanently verifiable and accessible!

There are two equally important ways to contribute to OpenFace: **contributing infrastructure** (storage, bandwidth, or mirrors) and **contributing code & specifications**.

---

## 1. Contribute Infrastructure (No Coding Required)

- **Run a Community Seeder:** Allocate any spare disk budget (`50GB` to `20TB`) with `ghcr.io/openface-ai/openface-seeder:latest` or the native `openface-seeder` binary. Use the live Storage Pledge Planner at [https://openface.co](https://openface.co) under **Swarm Health**.
- **Seed Your Existing Hugging Face Cache (Zero Extra Disk):** Run `openface seed-hf-cache --seed` to share models already sitting in `~/.cache/huggingface/hub/` via zero-copy symlinks without duplicating weights.
- **Launch an Independent Mirror:** Run `ghcr.io/openface-ai/openface-api:latest` with `-e OPENFACE_UPSTREAM_MIRROR=https://openface.co` to continuously mirror both `catalog.jsonl` and verified `.torrent` blobs.
- **Propose Tier-0 / Tier-1 Archives:** Open an **Archive / Noah's Ark Request** issue to propose high-value open-weight models or multi-TB dataset subsets (`--include-prefix` / `--subset`).

---

## 2. Contribute Code

### Prerequisites
- Go 1.24+ (pure Go, zero CGO dependencies required for static builds).
- No Node.js build pipeline is required for `web/` — the frontend is intentionally zero-build vanilla HTML/CSS/JS so it can be mirrored anywhere (including static hosts, IPFS, and Tor).

### Local Development & Verification
Before opening a pull request, please verify:

```bash
go vet ./...
go test -race -count=1 ./...
CGO_ENABLED=0 go build ./cmd/openface
CGO_ENABLED=0 go build ./cmd/openface-api
CGO_ENABLED=0 go build ./cmd/openface-seeder
sh -n web/install.sh
```

### Engineering Standards
- **Determinism first:** Changes to `pkg/bencode` or `pkg/torrentpack` must preserve bit-identical `infohash_v1` and `infohash_v2` outputs for Spec v1 archives.
- **Defense in depth:** Validate all external paths, URLs, infohashes, and JSON payloads with explicit size/length bounds. Never weaken CSP (`script-src 'self'`), fail-closed auth gates, or SHA-256 verification.
- **No synthetic telemetry:** Never fabricate seeder counts, fake health badges, or placeholder metrics.
- **Write tests:** Include unit or race-safe integration tests alongside bug fixes and new features.
- **Keep commits clean:** Use clear, scoped commit messages (e.g. `feat(seeder): ...`, `fix(hfproxy): ...`, `security: ...`).

---

## 3. License

By contributing to any `openface-ai` repository, you agree that your contributions will be licensed under the **MIT License**.
