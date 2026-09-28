# 📖 Welcome to the Terminal Landing Page Wiki

Welcome to the official documentation and architecture guide for the **Terminal Landing Page & Developer Portfolio**.

This wiki provides in-depth technical documentation, architectural decisions, customization guides, and workflow details for extending the terminal interface.

🔗 **Live Deployment:** [https://lasithadilshan.github.io/terminal-landing-page.github.io/](https://lasithadilshan.github.io/terminal-landing-page.github.io/)  
📦 **Source Repository:** [lasithadilshan/terminal-landing-page.github.io](https://github.com/lasithadilshan/terminal-landing-page.github.io)

---

## 📑 Table of Contents

1. [Architecture Overview](#-architecture-overview)
2. [Core Components](#-core-components)
   - [1. Terminal Window & Shell](#1-terminal-window--shell)
   - [2. Command Line Interface (CLI)](#2-command-line-interface-cli)
   - [3. WinBox Modal Engine](#3-winbox-modal-engine)
   - [4. Multi-Theme Engine](#4-multi-theme-engine)
   - [5. CRT Retro Phosphor Overlay](#5-crt-retro-phosphor-overlay)
3. [Developer Guides](#-developer-guides)
   - [How to Add a New CLI Command](#how-to-add-a-new-cli-command)
   - [How to Add a New Theme](#how-to-add-a-new-theme)
   - [How to Update Modal Content](#how-to-update-modal-content)
4. [Deployment & Cache Invalidation](#-deployment--cache-invalidation)

---

## 🏗️ Architecture Overview

The project is intentionally built with **zero external build pipelines** and **no heavy JavaScript frameworks**. It leverages native web primitives for maximum performance, instantaneous load times, and longevity:

```text
┌─────────────────────────────────────────────────────────────┐
│                       Browser Viewport                      │
│                                                             │
│   ┌─────────────────────────────────────────────────────┐   │
│   │               CRT Scanline Overlay                  │   │
│   └─────────────────────────────────────────────────────┘   │
│                                                             │
│   ┌─────────────────────────────────────────────────────┐   │
│   │             Terminal Window Container               │   │
│   │  ┌───────────────────────────────────────────────┐  │   │
│   │  │ Titlebar Controls (close, minimize, theme)    │  │   │
│   │  ├───────────────────────────────────────────────┤  │   │
│   │  │ Direct Modules Navigation (./about, ./contact)│  │   │
│   │  ├───────────────────────────────────────────────┤  │   │
│   │  │ Terminal Body: Prompt, Social Cards, CLI Row  │  │   │
│   │  ├───────────────────────────────────────────────┤  │   │
│   │  │ Statusbar (Mode, Encoding, Live Clock, Specs) │  │   │
│   │  └───────────────────────────────────────────────┘  │   │
│   └─────────────────────────────────────────────────────┘   │
│                                                             │
│   ┌───────────────────────┐     ┌───────────────────────┐   │
│   │  WinBox Modal: About  │     │ WinBox Modal: Contact │   │
│   └───────────────────────┘     └───────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
