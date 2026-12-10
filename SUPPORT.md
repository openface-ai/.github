# Support & Resources

Need help running a seeder node, setting up an independent mirror, or using the OpenFace CLI?

- **Live Reference Hub & Docs:** [https://openface.co](https://openface.co)
- **Automated AI Agent Setup Guide:** [https://openface.co/agent-setup.txt](https://openface.co/agent-setup.txt)
- **Bug Reports & Feature Requests:** [Open an Issue](https://github.com/openface-ai/openface/issues/new/choose)
- **Security Vulnerabilities (Private):** [GitHub Security Advisories](https://github.com/openface-ai/openface/security/advisories/new)
- **License & Takedown Notices:** [https://openface.co/takedown.html](https://openface.co/takedown.html)

## Common Quick Checks

1. **Verify CLI version:** `openface version`
2. **Dry-run seeder adoption without writing to disk:**
   ```bash
   openface-seeder --api https://openface.co --data-dir ~/.openface-seeder --budget 100GB --dry-run --once
   ```
3. **Check live catalog health:**
   ```bash
   curl -fsSL https://openface.co/api/v1/stats
   ```
