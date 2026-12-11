# CloisterCode

**Security-hardened AI coding assistant** based on upstream [OpenCode](https://github.com/anomalyco/opencode) (MIT License), with vulnerability remediation, dependency hardening, and non-root container defaults.

> **Attribution & Notice:** CloisterCode is an independent security-hardened distribution derived from OpenCode under the MIT License (see `LICENSE` and `NOTICE.md`). It is not affiliated with, sponsored by, or endorsed by the upstream OpenCode project.

## Security Hardening Applied
- Removed unmaintained release-script lockfiles containing High CVEs (`sharp`, `undici`, `ws`).
- Hardened `packages/cli/Dockerfile` with a dedicated non-root user (`USER shieldcode`, UID 10001) to resolve `DS-0002`.
- Verified **0 Critical / 0 High CVEs, 0 Secrets, 0 High Misconfigurations** with Aqua Trivy.

## Quick Start
```bash
bun install
bun run dev serve --hostname 127.0.0.1 --port 4096
```
