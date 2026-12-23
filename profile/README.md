<p align="center">
  <img src="https://raw.githubusercontent.com/yantna/.github/main/profile/assets/yantna_banner.jpg" alt="Yantna — AI-Native Systems & Provable Security" width="100%">
</p>

<h2 align="center">Yant AI-Native Systems &amp; Provable Security</h2>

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

### Ecosystem Architecture

<p align="center">
  <img src="https://raw.githubusercontent.com/yantna/.github/main/profile/assets/ecosystem_map.svg" alt="Yantna Ecosystem Architecture" width="100%">
</p>

| Repository | Role | Key Guarantees |
| :--- | :--- | :--- |
| **[`yantna/yant`](https://github.com/yantna/yant)** | Core AI-native (90/10) systems language (`v2.8.0`) | Zero-dep Rust, ISO C99 + Cranelift JIT, `uses [...]`, PQC (`ML-KEM-768`/`X-Wing`/`ML-DSA-65`), `yant prove`, 12-tool MCP |
| **[`yantna/kala`](https://github.com/yantna/kala)** | Deterministic, verifiable ML engine | Pure `uses []` kernels, `pre`/`post` SGD contracts, BLAKE2b-256 checkpoints, C99 `-O3` |
| **[`yantna/seabox`](https://github.com/yantna/seabox)** | Living autonomous ML ecosystem (`v0.8.0`) | Scout/Healer/Guardian, Dream Mode, Multi-Pod Ocean, `E247` Capability Ratchet, deterministic replay |
| **[`yantna/sonar`](https://github.com/yantna/sonar)** | Private evolving acoustic dialect (`v0.2.0`) | `X-Wing` + `ML-DSA-65` envelopes, Honey Encryption decoys, forward-secrecy ratchet, 10% Rosetta Stone |
| **[`yantna/showcase`](https://github.com/yantna/showcase)** | Production reference applications | Zero-Trust AI Agent Sandbox (`uncertain[T]`, `Human.Approve`) & Honey Encryption Deception Vault |
| **[`yantna/setup-yant`](https://github.com/yantna/setup-yant)** | Official GitHub Action & installers | `yantna/setup-yant@v1`, `install.sh`, `install.ps1` (SHA-256 verified) |
| **[`yantna/homebrew-tap`](https://github.com/yantna/homebrew-tap)** | Official Homebrew distribution | `brew install yantna/tap/yant` for macOS and Linux |
| **[`yantna/scoop-bucket`](https://github.com/yantna/scoop-bucket)** | Official Scoop distribution | `scoop install yantna/yant` for Windows (plus WinGet manifest in `packaging/winget/`) |

---

### 中文简介（Simplified Chinese）

**Yantna** 致力于构建面向 AI 的系统语言与可验证安全生态：核心语言 **[Yant](https://github.com/yantna/yant)**（`v2.8.0`）采用零依赖 Pure Rust 编写并直出标准 ISO C99 与 Cranelift JIT，内置 `uses [...]` 权限边界、后量子密码学（ML-KEM-768 / X-Wing / ML-DSA-65）、`yant prove` 契约证明与 12 工具 MCP 服务器；配套涵盖 **[Kala](https://github.com/yantna/kala)**、**[Seabox](https://github.com/yantna/seabox)**、**[Sonar](https://github.com/yantna/sonar)** 与 **[Showcase](https://github.com/yantna/showcase)**。详情请参阅 [中文文档 (ZH)](https://yantna.github.io/yant/zh/)。
