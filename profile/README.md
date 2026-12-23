<p align="center">
  <img src="https://raw.githubusercontent.com/yantna/.github/main/profile/assets/yantna_banner.jpg" alt="Yantna — AI-Native Systems & Provable Security" width="100%">
</p>

<h2 align="center">Yant AI-Native Systems &amp; Provable Security</h2>

<p align="center">
  Building <strong><a href="https://github.com/yantna/yant">Yant</a></strong>, <strong><a href="https://github.com/yantna/kala">Kala</a></strong>, and <strong><a href="https://github.com/yantna/seabox">Seabox</a></strong> — an AI-native (90/10) systems programming language, deterministic verifiable ML engine, and capability-bounded autonomous system caretaker.
</p>

<p align="center">
  <a href="https://github.com/yantna/yant">Yant Compiler</a> &middot;
  <a href="https://github.com/yantna/kala">Kala Verifiable ML</a> &middot;
  <a href="https://github.com/yantna/seabox">Seabox (Swimmer)</a> &middot;
  <a href="https://github.com/yantna/sonar">Sonar (Dialect)</a> &middot;
  <a href="https://github.com/yantna/showcase">Showcase</a> &middot;
  <a href="https://github.com/yantna/homebrew-tap">Homebrew Tap</a> &middot;
  <a href="https://yantna.github.io/yant/">Docs (EN)</a> &middot;
  <a href="https://yantna.github.io/yant/th/">คู่มือ (TH)</a> &middot;
  <a href="https://yantna.github.io/yant/zh/">中文文档 (ZH)</a>
</p>

---

### Ecosystem Map

```mermaid
graph LR
  Y["Yant Compiler (v2.7.0)<br/>Pure Rust -> ISO C99"]
  K["Kala<br/>Deterministic ML"]
  SB["Seabox (v0.8.0)<br/>Autonomous Swimmers"]
  SO["Sonar (v0.2.0)<br/>PQC Acoustic Dialect"]
  SH["Showcase<br/>Sandbox & Deception Vault"]
  HT["Homebrew Tap<br/>macOS / Linux Install"]
  SC["Scoop / WinGet<br/>Windows Install"]
  SY["setup-yant Action<br/>CI & One-Line Install"]

  Y --> K
  Y --> SB
  Y --> SO
  Y --> SH
  Y --> HT
  Y --> SC
  Y --> SY
  SO -. "Herd Immunity Pulses" .-> SB
  K -. "Deterministic Core" .-> SB
```

| Repository | Role | Key Guarantees |
| :--- | :--- | :--- |
| **[`yantna/yant`](https://github.com/yantna/yant)** | Core AI-native (90/10) systems language & compiler (`v2.7.0`) | Zero-dep Rust, ISO C99, `uses [...]` capabilities, `f32`/`tensor`, PQC (`ML-KEM-768`/`X-Wing`/`ML-DSA-65`), `yant prove`, 12-tool MCP |
| **[`yantna/kala`](https://github.com/yantna/kala)** | Deterministic, verifiable ML engine | Pure `uses []` kernels, `pre`/`post` SGD contracts, BLAKE2b-256 checkpoints, C99 `-O3` |
| **[`yantna/seabox`](https://github.com/yantna/seabox)** | Living autonomous ML ecosystem (`v0.8.0`) | Scout/Healer/Guardian, Dream Mode, Multi-Pod Ocean, Aquarium Dashboard + WebSocket daemon |
| **[`yantna/sonar`](https://github.com/yantna/sonar)** | Private evolving acoustic dialect (`v0.2.0`) | `X-Wing` + `ML-DSA-65` envelopes, Honey Encryption decoys, forward-secrecy ratchet, 10% Rosetta Stone |
| **[`yantna/showcase`](https://github.com/yantna/showcase)** | Production reference applications | Zero-Trust AI Agent Sandbox (`uncertain[T]`, `Human.Approve`) & Honey Encryption Deception Vault |
| **[`yantna/setup-yant`](https://github.com/yantna/setup-yant)** | Official GitHub Action & installers | `yantna/setup-yant@v1`, `install.sh`, `install.ps1` (SHA-256 verified) |
| **[`yantna/homebrew-tap`](https://github.com/yantna/homebrew-tap)** | Official Homebrew distribution | `brew install yantna/tap/yant` for macOS and Linux |
| **[`yantna/scoop-bucket`](https://github.com/yantna/scoop-bucket)** | Official Scoop distribution | `scoop install yantna/yant` for Windows (plus WinGet manifest in `packaging/winget/`) |

### Ecosystem Repositories
- **[`yantna/yant`](https://github.com/yantna/yant)** — Zero-dependency Pure Rust compiler &rarr; strict ISO C99 across Linux, macOS, and Windows.
- **[`yantna/kala`](https://github.com/yantna/kala)** — Deterministic, verifiable machine learning framework written in Yant with pure `uses []` kernels, `pre`/`post` contracts, and RFC 7693 BLAKE2b-256 tamper-proof checkpoints.
- **[`yantna/seabox`](https://github.com/yantna/seabox)** — Living, capability-bounded autonomous ML caretaker (*Swimmer*) — heartbeat vitals, deterministic online genome learning, persistent memory, immune system &amp; antibody memory, scoped `FS.Read` / `Net.Https` channels, `uncertain[T]`, `E247` Capability Ratchet, formal proofs, and deterministic offline replay.
- **[`yantna/sonar`](https://github.com/yantna/sonar)** — Private, generation-mutating acoustic dialect for autonomous Swimmers sealed with Yant PQC envelopes, Honey Encryption decoys, and a 10% Human Rosetta Stone.
- **[`yantna/showcase`](https://github.com/yantna/showcase)** — Production reference apps: Zero-Trust AI Agent Sandbox (`AI.Infer` + `untrusted[T]` + `uncertain[T]` + `Human.Approve`) and Honey Encryption &amp; Canary Deception Vault.
- **[`yantna/setup-yant`](https://github.com/yantna/setup-yant)** — Official GitHub Action (`yantna/setup-yant@v1`) and one-line installers (`install.sh` / `install.ps1`) with SHA-256 verification.
- **[`yantna/homebrew-tap`](https://github.com/yantna/homebrew-tap)** — Official Homebrew tap (`brew install yantna/tap/yant`) for macOS and Linux.
- **[`yantna/scoop-bucket`](https://github.com/yantna/scoop-bucket)** — Official Scoop bucket (`scoop install yantna/yant`) for Windows (WinGet manifest in `packaging/winget/`).


### 中文简介（Simplified Chinese）

**Yantna** 致力于构建面向 AI 的系统语言与可验证安全生态：核心语言 **[Yant](https://github.com/yantna/yant)**（`v2.7.0`）采用零依赖 Pure Rust 编写并直出标准 ISO C99，内置 `uses [...]` 权限边界、后量子密码学（ML-KEM-768 / X-Wing / ML-DSA-65）、`yant prove` 契约证明与 12 工具 MCP 服务器；配套项目涵盖确定性机器学习引擎 **[Kala](https://github.com/yantna/kala)**、自治 ML 生态系统 **[Seabox](https://github.com/yantna/seabox)**、私有声学密语协议 **[Sonar](https://github.com/yantna/sonar)** 以及零信任参考应用 **[Showcase](https://github.com/yantna/showcase)**。详情请参阅 [中文文档 (ZH)](https://yantna.github.io/yant/zh/)。
