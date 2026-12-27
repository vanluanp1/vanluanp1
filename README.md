<h1 align="center">Systems, Networking &amp; Local-First Product Engineering</h1>

<p align="center">
  Building deterministic desktop control planes, zero-dependency Rust tooling, mobile-network infrastructure, and offline-first Android applications.
</p>

<p align="center">
  <img alt="Rust" src="https://img.shields.io/badge/Rust-Systems%20%26%20Desktop-orange?logo=rust" />
  <img alt="Android" src="https://img.shields.io/badge/Android-Kotlin%20%7C%20Java%20%7C%20Compose-3ddc84?logo=android&logoColor=white" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-Web%20%26%20Platforms-3178c6?logo=typescript&logoColor=white" />
  <img alt="Networking" src="https://img.shields.io/badge/Networking-WFP%20%7C%20TLS%20%7C%20Proxies%20%7C%20RNDIS-0f766e" />
  <img alt="AI Agents" src="https://img.shields.io/badge/AI%20Tooling-MCP%20Servers%20%26%20Automation-6366f1" />
</p>

---

### Featured Open-Source Projects

| Project | Stack | Highlights |
| --- | --- | --- |
| [**simlink-4g**](https://github.com/vanluanp1/simlink-4g) | **Rust (egui, Win32/WFP) + Java (Android)** | Zero-root cellular 4G USB modem control plane & deterministic IP rotation engine for Windows with a mutual HMAC-SHA256 authenticated Android USB Agent (SL1), USB-pinned TLS IP verification, dynamic WFP routing, and zero-PII support diagnostics. |
| [**camoufox-manager**](https://github.com/vanluanp1/camoufox-manager) | **Rust (egui, Tokio, SQLite)** | Single-binary cross-platform isolated browser profile manager (Camoucat/Firefox + Chromium) with a native GUI, embedded web dashboard, local proxy relay, Argon2id + AES-256-GCM cross-OS backups, and a dual-transport MCP Server (18 tools). |
| [**focus-gate**](https://github.com/vanluanp1/focus-gate) | **Kotlin, Jetpack Compose, Room, Hilt** | Offline-first Android decision filter and deep-work execution app built with Clean Architecture and Material 3. |

---

### Core Engineering Focus

- **Native, Single-Binary Desktop Control Planes**: Rust + eframe/egui + bundled SQLite applications with zero heavy runtime overhead (no Electron/Node/Python required on end-user machines).
- **Low-Level OS & Network Engineering**: Windows IP Helper, dynamic Windows Filtering Platform (WFP) sessions, WinSock interface pinning (IP_UNICAST_IF), SetupAPI USB hardware mapping, Tokio proxy relays, and zero-root Android shell bridges.
- **Security & Local-First Design**: Mutual HMAC-SHA256 device pairing, Argon2id + AES-256-GCM portable archives, strict command allowlists, and typed-enum diagnostic reporting with zero PII leakage.
- **AI-Native Developer & Automation Workflows**: Model Context Protocol (MCP) servers, structured local APIs, and automated CI/CD verification pipelines.