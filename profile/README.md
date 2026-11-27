<div align="center">

# STUDIO 2201

**Independent engineering studio — websites, custom tools, real-world AI, and private infrastructure.**
*Backed by 17 public open-source repositories · Wayland GNOME & pure `std::` Rust · Strictly &le; 256 LOC per file*

[![Website](https://img.shields.io/badge/studio2201.com-1b5e4a?style=for-the-badge)](https://studio2201.com)
[![Contact](https://img.shields.io/badge/hello%40studio2201.com-b45b36?style=for-the-badge)](https://studio2201.com/#contact)
[![GNOME Suite](https://img.shields.io/badge/GNOME%2045--50-7%20Extensions-1b5e4a?style=for-the-badge&logo=gnome)](https://studio2201.com/lab#gnome)
[![CI/CD Gates](https://img.shields.io/badge/Rust%20CI%2FCD-5%20Security%20Gates-1b5e4a?style=for-the-badge&logo=rust)](https://studio2201.com/lab#products)

<p align="center">
  <a href="https://necrometer.dev/?u=studio2201">
    <img src="necrometer.svg" alt="Necrometer — studio2201" width="495">
  </a>
</p>

[**studio2201.com**](https://studio2201.com) · [**Services**](#-01--what-we-build-studio2201com) · [**GNOME Suite**](#-02--gnome-shell-desktop-suite-wayland-4550) · [**CI/CD Actions**](#-03--github-cicd-actions--supply-chain-security) · [**Doctrine**](#-04--engineering-doctrine)

</div>

---

## 01 · What We Build (studio2201.com)

Direct senior engineering for small businesses, creators, and technical teams — clear scope upfront, full ownership of code, domains, and hardware.

| Pillar | Scope | Page |
| :--- | :--- | :---: |
| **Websites & Web Services** | Custom static sites, Cloudflare Workers APIs, DNS & email routing, migrations | [studio2201.com/web](https://studio2201.com/web) |
| **Custom Tools, Apps & OS** | Practical web/desktop utilities, low-level systems work, AI-prototype hardening | [studio2201.com/tools](https://studio2201.com/tools) |
| **Real-World AI** | AI connected to hardware telemetry, diagnostic buses, public data & daily ops | [studio2201.com/ai](https://studio2201.com/ai) |
| **Private Cloud, Multi-Site NAS & Labs** | Geographically separated storage, encrypted replication, remote access & care | [studio2201.com/infrastructure](https://studio2201.com/infrastructure) |

Start a conversation: [**hello@studio2201.com**](mailto:hello@studio2201.com) · [**studio2201.com/#contact**](https://studio2201.com/#contact)

---

## 02 · GNOME Shell Desktop Suite (Wayland 45–50)

Seven cohesive Wayland-native extensions for GNOME Shell 45–50. Every extension runs **100% in-process** (zero external helper daemons), passes **`shexli`** with 0 errors and 0 warnings, and supports **One-Click Suite Color Sync**.

| Extension | Role | UUID & Latest | Highlights | Links |
| :--- | :--- | :--- | :--- | :---: |
| [**Kelp**](https://github.com/studio2201/kelp) | Auto-Tiler | `kelp@studio2201.github.io` (`v2.3.1`) | Octopus (2D Grid), Seahorse (Scroller) & Otter (Floating) layouts, stacking & focus borders | [Site](https://studio2201.github.io/kelp/) · [Release](https://github.com/studio2201/kelp/releases/latest) |
| [**Reef**](https://github.com/studio2201/reef) | Dock & Panel | `reef@studio2201.github.io` (`v1.4.0`) | Wayland pressure barriers, Kelp-aware window dodge & pill/edge panel styles | [Site](https://studio2201.github.io/reef/) · [Release](https://github.com/studio2201/reef/releases/latest) |
| [**Tide**](https://github.com/studio2201/tide) | App Launcher | `tide@studio2201.github.io` (`v1.3.1`) | Instant `Super` modal launcher, cross-workspace open-window search & fuzzy scoring | [Site](https://studio2201.github.io/tide/) · [Release](https://github.com/studio2201/tide/releases/latest) |
| [**Coral**](https://github.com/studio2201/coral) | App Grid | `coral@studio2201.github.io` (`v1.5.1`) | Alphabetical app grid & Smart Auto-Folder organizer into freedesktop categories | [Site](https://studio2201.github.io/coral/) · [Release](https://github.com/studio2201/coral/releases/latest) |
| [**Seabed**](https://github.com/studio2201/seabed) | Desktop Icons | `seabed@studio2201.github.io` (`v1.6.1`) | Native desktop icons inside `_backgroundGroup` with bidirectional drag-and-drop | [Site](https://studio2201.github.io/seabed/) · [Release](https://github.com/studio2201/seabed/releases/latest) |
| [**Shoal**](https://github.com/studio2201/shoal) | System Tray | `shoal@studio2201.github.io` (`v1.4.0`) | Wayland AppIndicator, `SNI`, DBusMenu & XWayland top-bar tray with Clutter shaders | [Site](https://studio2201.github.io/shoal/) · [Release](https://github.com/studio2201/shoal/releases/latest) |
| [**Sonar**](https://github.com/studio2201/sonar) | Audio Visualizer | `sonar@studio2201.github.io` (`v1.0.0`) | Mirrored 8-bit stereo corner spectrum speakers via in-process GStreamer PipeWire capture | [Site](https://studio2201.github.io/sonar/) · [Release](https://github.com/studio2201/sonar/releases/latest) |

```bash
# Quick install any Studio 2201 GNOME Shell extension:
gnome-extensions install --force <ext>@studio2201.github.io.shell-extension.zip
gnome-extensions enable <ext>@studio2201.github.io
```

---

## 03 · GitHub CI/CD Actions & Supply-Chain Security

Five fail-closed supply-chain & post-quantum security gates written in **pure `std::` Rust** (zero `crates.io` dependencies), orchestrated by [`studio2201/studio2201`](https://github.com/studio2201/studio2201) and [`studio2201/cli`](https://github.com/studio2201/cli) (`v0.1.8`).

| Tool | Question Answered | Latest | Page |
| :--- | :--- | :---: | :---: |
| [**Snip**](https://github.com/studio2201/snip) | *Did the AI leak secrets, PII, or broken RLS in this diff?* | `v0.2.9` | [studio2201.com/snip](https://studio2201.com/snip) |
| [**Vigil**](https://github.com/studio2201/vigil) | *How much of our risk comes from abandoned dependencies?* | `v0.2.11` | [studio2201.com/vigil](https://studio2201.com/vigil) |
| [**Aegis**](https://github.com/studio2201/aegis) | *Which RSA/ECC lines block our 2030 Post-Quantum migration?* | `v0.2.10` | [studio2201.com/aegis](https://studio2201.com/aegis) |
| [**Proven**](https://github.com/studio2201/proven) | *Does this binary byte-match its ML-DSA-65 attested source?* | `v0.2.9` | [studio2201.com/proven](https://studio2201.com/proven) |
| [**Boneyard**](https://github.com/studio2201/boneyard) | *Which repositories in our org are quietly accumulating debt?* | `v0.2.9` | [studio2201.com/boneyard](https://studio2201.com/boneyard) |
| [**Canary**](https://github.com/studio2201/canary) | *Negative failure testbed proving every gate fails closed* | — | [studio2201.com/canary](https://studio2201.com/canary) |

```bash
cargo install --git https://github.com/studio2201/cli && studio2201 install all && studio2201 check
```

```yaml
- uses: studio2201/studio2201@v1
  with:
    tools: 'all'
    fail-on: 'block'
```

---

## 04 · Engineering Doctrine

1. **The Page Rule (`<= 256` LOC)**: Every source file across all **17 public repositories** fits on a single human-auditable page.
2. **Zero External Bloat**: Pure `std::` Rust in CI/CD security tools; zero external subprocesses or npm dependencies in GNOME extensions and static web portals.
3. **Fail-Closed Verification**: Automated CI gates (`shexli`, headless GJS/GTK4 behavioral checks, and `canary` negative testbeds) guard every commit.
