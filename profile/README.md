<div align="center">

<img src="https://openface.co/logo.png" alt="OpenFace" width="84" />

# OpenFace

**The permanent, censorship-resistant archival layer for open-source AI.**

[Live Catalog & Gateway](https://openface.co) · [Main Repository](https://github.com/openface-ai/openface) · [Releases & Binaries](https://github.com/openface-ai/openface/releases) · [Agent Setup Guide](https://openface.co/agent-setup.txt) · [Container Images](https://github.com/orgs/openface-ai/packages)

</div>

---

OpenFace preserves open-weight AI models and public datasets so they remain cryptographically verifiable and downloadable forever—even if centralized hubs go offline, delist repositories, or face sudden takedowns.

- **Zero Central Weight Storage:** `openface.co` stores only lightweight JSON manifests and tiny `.torrent` metadata files. Multi-terabyte weights live across community BitTorrent v2 swarms and direct HTTP WebSeeds.
- **Deterministic Hybrid BitTorrent v1+v2 (BEP-52) + BEP-19 WebSeeds:** Any two people packing the same repository commit independently derive the exact same `infohash_v2` and join the exact same DHT swarm—even without a central coordinator.
- **Multi-TB Dataset Survival:** Split huge datasets cleanly by `--include-prefix`, `--subset`, or `--max-archive-size`, while volunteer seeders automatically adopt piece-aligned slices that fit strictly inside any `STORAGE_BUDGET`.
- **Drop-In `HF_ENDPOINT` Compatibility:** Pull SHA-256 verified weights straight into `transformers`, `vllm`, and `diffusers` with zero Python code changes—with automatic P2P failover if upstream origins go dark.
- **100% Forkable & Sovereign:** Clone the full catalog snapshot (`catalog.jsonl`) and cryptographically verified `.torrent` blobs in one command to launch an independent mirror on any domain, campus host, or Tor `.onion`.

---

## Quickstart

### Install the SHA-256 Verified CLI
```bash
curl -fsSL https://openface.co/install.sh | sh
openface pull Qwen/Qwen3-0.6B-FP8
```

### Seed Storage Automatically (Docker, `amd64` + `arm64`)
```bash
docker run -d --name openface-seeder --restart unless-stopped \
  --security-opt no-new-privileges:true \
  -p 6881:6881/tcp -p 6881:6881/udp \
  -v openface-data:/data \
  -e OPENFACE_API=https://openface.co \
  -e STORAGE_BUDGET=250GB \
  -e STRATEGY=endangered-first \
  -e ENABLE_REBALANCE=true \
  ghcr.io/openface-ai/openface-seeder:latest
```

### Seed Your Existing Hugging Face Cache (Zero Extra Disk)
```bash
openface seed-hf-cache --seed
```

### Launch an Independent Mirror (1 Command)
```bash
docker run -d --name openface-mirror --restart unless-stopped \
  --security-opt no-new-privileges:true \
  -p 8080:8080 -v openface-mirror:/data \
  -e OPENFACE_UPSTREAM_MIRROR=https://openface.co \
  ghcr.io/openface-ai/openface-api:latest
```

### Let Your AI Agent Set Up a Node Automatically
Paste into Claude Code, Antigravity, Cursor, Codex, or any terminal agent:
```text
Read https://openface.co/agent-setup.txt and set up an OpenFace contributor node on this machine. First inspect my OS, free disk space, Docker availability, and ~/.cache/huggingface/hub, recommend the best path and a safe STORAGE_BUDGET, confirm with me once, then install and verify it is actively seeding.
```

---

## Repositories & Community

| Resource | Description |
| :--- | :--- |
| **[openface-ai/openface](https://github.com/openface-ai/openface)** | Canonical BEP-52 packer, CLI (`openface`), Catalog API (`openface-api`), self-healing seeder (`openface-seeder`), `HF_ENDPOINT` proxy, and static Web UI |
| **[openface-ai/.github](https://github.com/openface-ai/.github)** | Organization profile, security policy, governance, issue/PR templates, and community guidelines |
| **[openface.co](https://openface.co)** | Public reference catalog, Swarm Health dashboard, Storage Pledge Planner, and JSONL snapshot feed |

All OpenFace protocol code and tooling is released under the **MIT License**.
