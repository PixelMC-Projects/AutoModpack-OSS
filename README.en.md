<p align="center">
  <img src="docs/logo.png" width="180" alt="AutoModpack OSS">
</p>

<h1 align="center">AutoModpack OSS</h1>

<p align="center">
  A custom fork of AutoModpack for <strong>Minecraft 1.20.1 (Forge)</strong> — fast modpack delivery via Alibaba Cloud OSS with offline release signatures and strict client safety.
</p>

<p align="center">
  <a href="README.md">简体中文</a> ·
  <strong>English</strong> ·
  <a href="https://github.com/PixelMC-Projects/AutoModpack-OSS/issues">Issues</a> ·
  <a href="LICENSE">LGPL-3.0</a>
</p>

---

Syncing modpack updates directly from a game server saturates server bandwidth, while manual zip installs are error-prone. **AutoModpack OSS** delivers signed modpack updates from **private Alibaba Cloud OSS** over your existing Minecraft login connection — giving players fast downloads without sacrificing trust or control.

## Features

| Feature | Description |
| --- | --- |
| **Fast Cloud Delivery** | Serves modpack files from Alibaba Cloud OSS instead of your game server's bandwidth, keeping updates fast even when many players join at once. |
| **Offline Release Signing** | Releases are signed offline on the publisher machine and verified file-by-file (path, size, SHA-256) by the client — a compromised game server cannot forge updates. |
| **Explicit Player Consent** | Clearly shows the managed scope before first sync, supports revoking consent anytime, and never forces automatic restarts, exits, or reconnects. |
| **Safe for Personal Files** | Preserves conflicting user-installed mods or local files instead of silently overwriting them. |
| **Resumable Staging & Zero Extra Infra** | Downloads into a staging area, reuses verified files after disconnects, and applies cleanly on the next manual restart — no extra domain or reverse proxy needed. |

## How It Works

Install the matching Forge `1.20.1` build on **both client and server**:

1. **Publish**: Sign and upload an immutable modpack release from your publisher machine to OSS; the game server only holds read-only OSS credentials.
2. **Preconfigure Trust**: Bundle the publisher's public key in `config/automodpack-oss/trust.json` inside your starter pack.
3. **Update**: Players join the server, review and accept the update prompt, download at full speed, and restart manually when ready.

## Further Reading

- [Deployment & Publishing Guide](docs/oss-deployment.md) · [Protocol & Security Model](docs/oss-protocol.md) · [Operator CLI](docs/oss-operator-cli.md) · [Testing & Development](docs/oss-testing.md)

---

<p align="center">
  Customized from <a href="https://github.com/Skidam/AutoModpack">AutoModpack</a> · Maintained by <a href="https://github.com/PixelMC-Projects">PixelMC</a> · Licensed under <a href="LICENSE">LGPL-3.0</a>
</p>
