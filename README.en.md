<div align="center">
  <img src="./assets/logo.png" alt="Xras Logo" width="108" height="108" />

  <h1>Xras</h1>

  <p><strong>Next-Generation Multi-Provider AI Coding Studio</strong></p>

[🇹🇷 Türkçe](./README.md) · **🇬🇧 English** · [🇪🇸 Español](./README.es.md) · [🇷🇺 Русский](./README.ru.md)

  <p>
    <a href="https://github.com/voltYazilim/xras-releases/releases/latest">
      <img src="https://img.shields.io/github/v/release/voltYazilim/xras-releases?label=Beta%20Release&color=e11d48&style=for-the-badge" alt="Latest Beta Release" />
    </a>
    <a href="https://github.com/voltYazilim/xras-releases/releases/latest">
      <img src="https://img.shields.io/badge/Platforms-Windows%20%7C%20macOS%20%7C%20Linux-18181b?style=for-the-badge" alt="Windows | macOS | Linux" />
    </a>
    <a href="https://github.com/voltYazilim/xras-releases/issues">
      <img src="https://img.shields.io/badge/Beta-Send%20Feedback-27272a?style=for-the-badge" alt="Send Feedback" />
    </a>
    <img src="https://img.shields.io/badge/Made%20in%20T%C3%BCrkiye-%F0%9F%87%B9%F0%9F%87%B7-be123c?style=for-the-badge" alt="🇹🇷 Made in Türkiye" />
  </p>

  <p>
    <a href="https://github.com/voltYazilim/xras-releases/releases/latest"><strong>Download Latest Release (Windows · macOS · Linux)</strong></a>
    &nbsp;·&nbsp;
    <a href="#screenshots">Screenshots</a>
    &nbsp;·&nbsp;
    <a href="#key-features">Features</a>
    &nbsp;·&nbsp;
    <a href="#download-and-installation">Installation</a>
    &nbsp;·&nbsp;
    <a href="https://github.com/voltYazilim/xras-releases/issues/new?labels=beta-feedback,bug">Report Bug / Suggest Feature</a>
  </p>
</div>

---

> **Beta Release Note:** Xras is currently in active **BETA** and offers full multi-platform support for **Windows, macOS, and Linux** as of `v0.3.0`. Use the in-app **Feedback** button or open an issue directly on [GitHub Issues](https://github.com/voltYazilim/xras-releases/issues) to report bugs or suggest new features.

## What Is Xras?

**Xras** is a multi-provider AI coding studio crafted in Türkiye, combining a streamlined, guided creation flow for newcomers (**Simple Mode**) with a full-featured code editor for professional software engineers (**Pro Mode**).

Without locking you into a single provider or model, Xras lets you code with **Anthropic Claude**, **OpenAI GPT**, **Google Gemini**, **DeepSeek**, local models via **Ollama / LM Studio**, or your existing developer subscriptions—all inside one workspace where you can review changes line by line, preview apps live, and ship projects effortlessly.

---

<a id="screenshots"></a>
## Screenshots

<sub><i>Note: Xras provides full interface support in Türkçe, English, Español, and Русский. The screenshots below showcase the workspace using a representative demo project (<code>novapay-web</code>) and well-known public AI models.</i></sub>

### 1. Simple Mode — From Idea to App in Seconds
Start building from scratch or pick a ready-made starter template in seconds. Choose your preferred model, describe your task in your own language, and build together with Xras.

![Xras Simple Mode Home Screen](./assets/showcase-simple-home.png)

### 2. Live Preview, Inline Diff Review, and Running Terminals
Watch AI steps, live thinking summaries, per-file diff summaries, and running local dev servers in real time while previewing your application live in the embedded right-hand browser pane.

![Xras Simple Mode Live AI Coding and Preview](./assets/showcase-simple-chat.png)

### 3. Pro Mode — Full-Featured Coding Environment (Dark Theme)
A focused 6-panel activity bar, project file explorer, syntax-highlighted code editor, Git tracking, inline diff review (**Accept / Revert**), and a side-by-side AI panel—all in one window.

![Xras Pro Mode Dark Theme](./assets/showcase-pro-dark.png)

### 4. Light Theme & Multi-Provider Model Picker
Eye-friendly dark and light themes crafted for long coding sessions. Switch with one click between **Claude Sonnet 4.5**, **Claude Opus 4.1**, **GPT-4.1**, **o3**, **Gemini 2.5 Pro**, **DeepSeek R1**, and any other connected models.

![Xras Pro Mode Light Theme and Multi-Provider Model Picker](./assets/showcase-pro-light.png)

### 5. Multi-Provider Setup & Official Subscription Connections
Store API keys securely in your operating system's native keychain, connect your existing developer subscriptions, or run 100% locally with **Ollama / LM Studio**.

![Xras Providers and Subscription Settings](./assets/showcase-settings-providers.png)

---

<a id="key-features"></a>
## Key Features

| Feature | Description |
| :--- | :--- |
| **Simple Mode & Pro Mode** | Switch in one click between a clean chat + live preview workflow and a full Pro IDE featuring a file explorer, code editor, and Git tools. |
| **Multi-Provider & Model Freedom** | Native support for Anthropic, OpenAI, Google Gemini, DeepSeek, OpenRouter, Groq, Mistral, xAI, and local Ollama / LM Studio models. |
| **Live Terminal & Thinking Stream** | Click any running command row to inspect live `stdout`/`stderr` output in real time while following the model's live reasoning summary. |
| **Embedded Browser & Live Preview** | Test web apps across desktop, tablet, and mobile viewports without leaving the studio. |
| **Subagents & Smart Session Management** | Delegate complex tasks to subagents in parallel, search sessions organized by project instantly, and import past sessions. |
| **Queue While Busy & Send Now** | Queue follow-up instructions while the agent is working (`Enter`) or steer it immediately when needed (`Ctrl+Enter` / `Cmd+Enter`). |
| **3-OS Native Desktop Support** | Dedicated native desktop builds for **Windows x64**, **macOS (Apple Silicon M1–M4 & Intel)**, and **Linux (Ubuntu / Debian)**. |
| **Signed 1-Click Auto-Updates** | Receive cryptographically signed updates directly inside Xras on Windows (NSIS), macOS (`.app.tar.gz`), and Linux (`.AppImage`). |
| **4 Full Interface Languages & Accessibility** | Complete UI localization in **Türkçe, English, Español, and Русский**, paired with WCAG 2.1 AA–compliant dark and light themes. |

---

## Supported Providers & Featured Models

- **Anthropic:** Claude Sonnet 4.5, Claude Opus 4.1, Claude Haiku 4.5
- **OpenAI:** GPT-4.1, o3, GPT-4o
- **Google Gemini:** Gemini 2.5 Pro, Gemini 2.5 Flash
- **DeepSeek:** DeepSeek R1, DeepSeek V3
- **Subscriptions & Ecosystem:** Claude, ChatGPT / Codex, GitHub Copilot, Google Antigravity
- **Local & Other Providers:** Ollama, LM Studio, OpenRouter, Groq, Mistral, xAI, and custom OpenAI-compatible endpoints

---

<a id="download-and-installation"></a>
## Download & Installation (`v0.3.0` · Windows, macOS, Linux)

Download the latest installers for your operating system from the [Latest Release](https://github.com/voltYazilim/xras-releases/releases/latest) page.

### Windows (x64)

- **`Xras_x.x.x_x64-setup.exe`** — NSIS installer (**recommended** — supports built-in 1-click auto-updates)
- **`Xras_x.x.x_x64_en-US.msi`** — Standard MSI installer

Run the downloaded installer and follow the setup wizard.

### macOS (Apple Silicon M1–M4 & Intel)

- **`Xras_x.x.x_aarch64.dmg`** — Apple Silicon Macs (M1, M2, M3, M4)
- **`Xras_x.x.x_x64.dmg`** — Intel Macs (x64)

Open the `.dmg` image and drag **Xras** into your **Applications** folder. Built-in 1-click auto-updates are supported via signed `.app.tar.gz` update bundles.

> **macOS Beta Gatekeeper Note:** Because Beta builds are ad-hoc signed, macOS may show an *"unidentified developer"* warning on first launch. To allow Xras, open **System Settings → Privacy & Security → Open Anyway**, or run the following command in Terminal:
>
> ```bash
> xattr -cr /Applications/Xras.app
> ```

### Linux — Ubuntu / Debian (Ubuntu 22.04+, 24.04, Debian 12+)

- **`.deb` Package:**

  ```bash
  sudo apt install ./Xras_x.x.x_amd64.deb
  ```

- **Portable `.AppImage`** *(supports built-in 1-click auto-updates)*:

  ```bash
  chmod +x Xras_x.x.x_amd64.AppImage && ./Xras_x.x.x_amd64.AppImage
  ```

> **Automatic Updates:** Once installed, Xras checks for new versions in the background and lets you install signed updates in one click from the top bar (**Update**) on Windows (NSIS), macOS (`.app.tar.gz`), and Linux (`.AppImage`).

---

## Beta Feedback & Support

Help us make Xras even better during Beta:

- **In-app:** Click the **Feedback** button in the top bar to submit a bug report or feature request along with basic system info (excluding API keys and chat contents) in one click.
- **On GitHub:** [Open a New Feedback / Bug Report](https://github.com/voltYazilim/xras-releases/issues/new?labels=beta-feedback)

---

<div align="center">
  <sub>© Volt Yazılım · <strong>Xras</strong> — 🇹🇷 Made in Türkiye · This repository is dedicated exclusively to official release installers, showcase materials, and Beta feedback.</sub>
</div>
