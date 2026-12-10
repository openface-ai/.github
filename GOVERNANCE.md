# OpenFace Governance & Protocol Principles

OpenFace is structured as an open, forkable protocol and neutral archival index—designed to survive any single domain, server, or maintainer.

## 1. Core Architectural Principles

- **Neutral Editorial Index, Not a File Host:** The `openface.co` reference gateway stores only kilobyte-scale JSON metadata manifests and `.torrent` files. It hosts zero model binaries and proxies zero weight traffic.
- **No Central Kill Switch:** Demoting or delisting an entry from an OpenFace gateway's editorial index removes it only from that gateway's catalog and BEP-19 WebSeed redirector. Independent BitTorrent v2 swarms, Mainline DHT peers, and volunteer disks operate autonomously and are never remotely wiped.
- **Coordinator-Free Determinism:** Canonical packing (`Spec v1`) guarantees that any two contributors packing the same commit derive identical `infohash_v1` and `infohash_v2` identifiers without coordinating through `openface.co`.
- **100% Forkable Metadata:** Every gateway exposes `/api/v1/snapshot/catalog.jsonl` and `/api/v1/torrents/{infohash_v2}.torrent` so anyone can spin up an independent, cryptographically verified mirror in minutes.

## 2. Cryptographic Attestation & Witness Model

- Published manifests may be signed with **Ed25519 witness keys** (`openface keygen`), allowing independent operators, labs, and universities to attest that a repository's Merkle root matches an upstream Git commit and LFS SHA-256 digests.
- Reference gateway operators publish their accepted witness keys transparently via `/api/v1/witnesses`. Independent mirrors are free to configure any witness key set they trust.

## 3. Editorial Curation & Takedown Handling

- **Tier 0 ("Noah's Ark")** prioritizes foundational, broadly reusable open-weight models and public datasets under permissive or open-research licenses.
- Maintainers review valid copyright, license, or legal takedown notices submitted through the published takedown policy ([https://openface.co/takedown.html](https://openface.co/takedown.html)) and can cleanly delist entries from the reference gateway's editorial index without affecting autonomous third-party P2P networks.

## 4. Sustainability & Funding

- All protocol code, CLI tooling, and mirror software remain **MIT licensed** forever.
- No paywalls on open weights, no proprietary lock-in, and no speculative project tokens.
- Community donations and sponsorships go solely toward shared infrastructure (reference catalog servers, public trackers, and bandwidth).
