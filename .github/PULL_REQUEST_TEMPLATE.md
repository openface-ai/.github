## Summary

Describe what this pull request changes and why.

## Verification Checklist

- [ ] `go vet ./...` passes cleanly
- [ ] `go test -race -count=1 ./...` passes cleanly
- [ ] Static builds (`CGO_ENABLED=0 go build ./cmd/openface ./cmd/openface-api ./cmd/openface-seeder`) succeed
- [ ] Security & integrity checks preserved (path traversal guards, SHA-256 verification, strict CSP, fail-closed auth, no credential leaks)
- [ ] Canonical Spec v1 determinism (`infohash_v1` / `infohash_v2`) is preserved
- [ ] Zero secrets, private keys, tokens, or personal credentials included
- [ ] Docs / `README.md` / `web/agent-setup.txt` updated if user-facing behavior changed
