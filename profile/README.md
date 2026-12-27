<p align="center">
  <img src="https://raw.githubusercontent.com/benthica/.github/main/profile/assets/brand/banner.jpg" alt="Benthica — AI-Native Systems & Provable Security" width="100%">
</p>

<h2 align="center">Isurus AI-Native Systems &amp; Provable Security</h2>

<p align="center">
  <a href="https://github.com/benthica/isurus">Isurus Compiler</a> &middot;
  <a href="https://github.com/benthica/shoal">Shoal ML</a> &middot;
  <a href="https://github.com/benthica/sonar">Sonar Dialect</a> &middot;
  <a href="https://github.com/benthica/seabox">Seabox</a> &middot;
  <a href="https://github.com/benthica/glassbox">Glassbox</a> &middot;
  <a href="https://github.com/benthica/veil">Veil</a> &middot;
  <a href="https://github.com/benthica/terrarium">Terrarium</a> &middot;
  <a href="https://github.com/benthica/mycelium">Mycelium</a> &middot;
  <a href="https://github.com/benthica/amber">Amber</a> &middot;
  <a href="https://github.com/benthica/registry">Registry</a> &middot;
  <a href="https://benthica.github.io/isurus/">Docs (EN)</a> &middot;
  <a href="https://benthica.github.io/isurus/th/">คู่มือ (TH)</a> &middot;
  <a href="https://benthica.github.io/isurus/zh/">中文文档 (ZH)</a>
</p>

---

### Ecosystem Architecture

<p align="center">
  <img src="https://raw.githubusercontent.com/benthica/.github/main/profile/assets/ecosystem_map.svg" alt="Benthica Ecosystem Architecture" width="100%">
</p>

| Repository | Role | Key Guarantees |
| :--- | :--- | :--- |
| **[`benthica/isurus`](https://github.com/benthica/isurus)** | Core AI-native (90/10) systems language ([`v3.5.0`](https://github.com/benthica/isurus/releases/tag/v3.5.0)) | Zero-dep Rust, ISO C99 + Cranelift JIT (`--jit`), Closures + Trait Bounds, `uses [...]`, PQC, `isurus prove`, 102 stable / 13 experimental packages, 12-tool MCP |
| **[`benthica/shoal`](https://github.com/benthica/shoal)** | Deterministic, verifiable ML engine (`v0.3.0`) | Pure `uses []` kernels, `pre`/`post` SGD contracts, BLAKE2b-256 checkpoints, C99 `-O3` |
| **[`benthica/sonar`](https://github.com/benthica/sonar)** | Private evolving acoustic dialect (`v0.3.0`) | `X-Wing` + `ML-DSA-65` envelopes, Honey Encryption decoys, forward-secrecy ratchet, 10% Rosetta Stone |
| **[`benthica/seabox`](https://github.com/benthica/seabox)** | Autonomous ML &amp; Production Deception Sensor (`v0.9.0`) | Active Tarpit, SQLite WAL Sink, Multi-Pod Ocean, `E247` Capability Ratchet, Live Aquarium WS |
| **[`benthica/glassbox`](https://github.com/benthica/glassbox)** | AI Agent &amp; MCP Capability Firewall (`v1.0.0`) | MCP JSON-RPC gateway, `untrusted[str]` taint gates, `secret[str]` canary, `linear AuditReceipt`, Honey Tarpit |
| **[`benthica/veil`](https://github.com/benthica/veil)** | Zero-Oracle Secrets &amp; Lease Broker (`v0.1.0`) | Replaces `.env` with `HardwareKey` sealing, time-bounded `linear LeaseToken`, `E226` lure air-gap, Honey decoys |
| **[`benthica/terrarium`](https://github.com/benthica/terrarium)** | Living Ecosystem &amp; Conservation Arena (`v0.1.0`) | `linear EnergyPacket` compile-time conservation, `trait CreatureBrain`, pure capturing closures, `rc_live() == 0` |
| **[`benthica/mycelium`](https://github.com/benthica/mycelium)** | Zero-Trust Capability-Market Agent Swarm (`v0.1.0`) | Least-privilege `AgentNode` isolation, `linear TaskToken`, quorum closures, `uncertain[str]` escalation |
| **[`benthica/amber`](https://github.com/benthica/amber)** | Tamper-Evident Audit &amp; Ledger Engine (`v0.2.0`) | `linear AssetPacket`, `ML-DSA-65` + BLAKE2b chain, `isurus prove` SMT-LIB2 obligations, What-If replay SVG Diff |
| **[`benthica/showcase`](https://github.com/benthica/showcase)** | Production reference applications | Zero-Trust AI Agent Sandbox (`uncertain[T]`, `Human.Approve`) &amp; Honey Encryption Deception Vault |
| **[`benthica/setup-isurus`](https://github.com/benthica/setup-isurus)** | Official GitHub Action &amp; installers | `benthica/setup-isurus@v1`, `install.sh`, `install.ps1` (SHA-256 verified) |
| **[`benthica/homebrew-tap`](https://github.com/benthica/homebrew-tap)** | Official Homebrew distribution | `brew install benthica/tap/isurus` for macOS and Linux |
| **[`benthica/registry`](https://github.com/benthica/registry)** | Signed package registry | 39 distinct packages / 41 immutable ML-DSA-65 signed TOML records |
| **[`benthica/scoop-bucket`](https://github.com/benthica/scoop-bucket)** | Official Scoop distribution | `scoop install benthica/isurus` for Windows (plus WinGet manifest in `packaging/winget/`) |

---

### 中文简介（Simplified Chinese）

**Benthica** 致力于构建面向 AI 的系统语言与可验证安全生态：核心语言 **[Isurus](https://github.com/benthica/isurus)**（[`v3.5.0`](https://github.com/benthica/isurus/releases/tag/v3.5.0)，102 stable / 13 experimental 包）采用零依赖 Pure Rust 编写并直出标准 ISO C99 与 Cranelift JIT，内置 `uses [...]` 权限边界、闭包与 Trait Bounds、后量子密码学（ML-KEM-768 / X-Wing / ML-DSA-65）、`isurus prove` 契约证明与 12 工具 MCP 服务器；配套涵盖 **[Shoal](https://github.com/benthica/shoal)**、**[Sonar](https://github.com/benthica/sonar)**、**[Seabox](https://github.com/benthica/seabox)**、**[Glassbox](https://github.com/benthica/glassbox)**、**[Veil](https://github.com/benthica/veil)**、**[Terrarium](https://github.com/benthica/terrarium)**、**[Mycelium](https://github.com/benthica/mycelium)** 与 **[Amber](https://github.com/benthica/amber)**。详情请参阅 [中文文档 (ZH)](https://benthica.github.io/isurus/zh/)。
