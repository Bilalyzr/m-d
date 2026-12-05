<!-- ============================================================
     PROJECT HEADER
     Recruiters spend ~30 seconds here. Make it count.
     ============================================================ -->

<div align="center">

# M-Day — *for you*

**A zero-dependency, cycle-aware personal comfort sanctuary that adapts nutrition, movement, breathwork, and ambiance to your cycle day.**

[![License](https://img.shields.io/github/license/Bilalyzr/m-d)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-Single--File%20App-E34F26?logo=html5&logoColor=white)](index.html)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-brightgreen.svg)](index.html)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#-contributing)

[**Live Demo**](https://bilalyzr.github.io/m-d/) · [**Source Code**](index.html) · [**Report Bug**](https://github.com/Bilalyzr/m-d/issues/new?labels=bug) · [**Request Feature**](https://github.com/Bilalyzr/m-d/issues/new?labels=enhancement)

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [Testing](#-testing)
- [Deployment](#-deployment)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)
- [Acknowledgments](#-acknowledgments)

---

## 🔍 Overview

### The Problem
Most period and cycle trackers are clinical, notification-heavy, or gated behind accounts and subscriptions. When someone is actually having a low-energy or uncomfortable day, they rarely want charts and reminders—they want gentle, immediate comfort tailored to how they feel right now.

### The Solution
**M-Day (*for you*)** is a calm, single-file web sanctuary that asks only for your name and current cycle day (`1–40`), then personalizes the entire experience—ambient lighting, an expandable personal letter, neurochemical comfort food suggestions, gentle movement guidance, guided breathwork, and a curated Spotify playlist—with everything stored privately in your browser.

### Impact / Results
- ⚡ **0 build steps & 0 runtime dependencies** — runs from a single [`index.html`](index.html) file
- 🔒 **100% client-side privacy** — profile and care tray data never leave `localStorage`
- 🎯 **4 cycle phases mapped** across days `1–40` with automatic daily progression on return visits

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🕯️ **2-Step Entry Gate** | Captures name and cycle day (`1–40`) via numeric input or interactive slider with live phase preview |
| 🌗 **Phase-Reactive Ambiance** | Dynamically shifts CSS glow tokens (`menstrual`, `follicular`, `ovulation`, `luteal`) and copy per phase |
| ✉️ **The Vault** | Expandable wax-seal letter with staggered paragraph reveal animations |
| 🍓 **Comfort Menu & Care Tray** | Categorized food suggestions (*Endorphins*, *Serotonin*, *Anti-inflammatories*) with inline SVGs, Blinkit search links, and a persistent floating Care Tray |
| 🫧 **Guided Breathwork Orb** | Interactive breathing timer (`4s` inhale · `4s` hold · `6s` exhale) with `aria-live` cues |
| 🎵 **Curated Audio** | Embedded Spotify comfort playlist with phase-specific captions |
| ♿ **Accessible by Design** | Uses `inert` background locking while gated, `:focus-visible` rings, and `IntersectionObserver` scroll reveals |

---

## 🛠 Tech Stack

| Layer | Technologies |
|---|---|
| **Markup & Layout** | Semantic HTML5, inline SVG icon library |
| **Styling & Motion** | Modern CSS3 (Custom Properties, `@keyframes`, GPU-composited radial gradients, SVG noise grain) |
| **Logic & State** | Vanilla ES6+ JavaScript, `localStorage`, `IntersectionObserver`, `requestAnimationFrame` |
| **Typography & Audio** | Google Fonts (`Cormorant Garamond`, `Fraunces`, `Inter`), Spotify Embed |
| **Hosting** | Any static file host (GitHub Pages, Netlify, Vercel, or local browser) |

---

## 🏗 Architecture

```mermaid
flowchart TD
    A[Entry Gate: Name & Cycle Day 1-40] --> B[(localStorage: sanctuary_profile_v1)]
    A --> C[phaseFromDay]
    C --> D{Active Phase}
    D -->|Days 1-5| E[Menstrual]
    D -->|Days 6-13| F[Follicular]
    D -->|Days 14-16| G[Ovulation]
    D -->|Days 17-40| H[Luteal / PMS]
    E & F & G & H --> I[Update CSS data-phase & UI Content]
    I --> J[Comfort Menu & Blinkit Links]
    J --> K[(localStorage: sanctuary_tray_v1)]
```

**Key design decisions:**
- **Why a single `index.html` file with zero dependencies?** Instant portability—it can be opened directly from disk, shared as one file, or deployed to GitHub Pages with zero build pipeline or maintenance overhead.
- **Why `localStorage` instead of a backend database?** Cycle data is deeply personal; keeping `sanctuary_profile_v1` and `sanctuary_tray_v1` strictly in the browser guarantees privacy without auth friction.
- **Why DOM node construction over `innerHTML` for user/phase content?** All dynamic phase text and tray chips are rendered via `textContent` and `createElement` to prevent XSS.

---

## 🚀 Getting Started

### Prerequisites

- Any modern web browser (Chrome, Edge, Firefox, Safari)
- Optional: [Git](https://git-scm.com/) and a local HTTP server (e.g., VS Code Live Server or Python `http.server`)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Bilalyzr/m-d.git
cd m-d

# 2. Open directly in your browser (Windows)
start index.html
```

**Or serve locally over HTTP:**

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

### Environment Variables

This project runs entirely in the browser and requires **no environment variables** or `.env` files.

---

## 💻 Usage

1. **Enter your name** on the opening gate screen and click **continue** (or press `Enter`).
2. **Select your cycle day (`1–40`)** using the number input or range scrubber—the live preview updates your current phase in real time.
3. **Explore the sanctuary:**
   - Open **the vault** to read the letter.
   - Browse the **comfort menu**, tap any item to search it on Blinkit, or tap `+` to pin it to your **care tray** (with one-click copy to clipboard).
   - Start **take a quiet breath** for a guided `4-4-6` breathing cycle.
   - Click the **phase pill** in the hero header anytime to update your cycle day.

---

## 📁 Project Structure

```
m-d/
├── index.html    # Complete single-file application (HTML, CSS, inline SVGs, and JS)
└── README.md     # Project documentation
```

---

## 🧪 Testing

No automated test suite is configured yet. To manually verify changes:

1. Open `index.html` in a browser and test all four cycle day ranges (`1–5`, `6–13`, `14–16`, `17–40`).
2. Verify `localStorage` persistence (`sanctuary_profile_v1` and `sanctuary_tray_v1`) across page reloads.
3. Check keyboard navigation (`Tab`, `Enter`, `:focus-visible`) and screen-reader `aria-live` announcements.

---

## 📦 Deployment

This is a static single-page site and can be hosted anywhere:

- **GitHub Pages:** Push to `main` and enable **Settings → Pages → Deploy from a branch (`main` / `/root`)**.
- **Netlify / Vercel / Cloudflare Pages:** Connect the repository with no build command and `.` as the publish directory.

---

## 🗺 Roadmap

- [x] 2-step personalized entry gate with cycle day scrubber
- [x] 4-phase adaptive theming and comfort food recommendations
- [x] Persistent floating Care Tray with clipboard export
- [x] Guided `4-4-6` breathwork orb
- [ ] Add `LICENSE` and `CONTRIBUTING.md` files
- [ ] Offline PWA support (`manifest.json` + service worker)
- [ ] Customizable letter content and playlist selector in UI

See [open issues](https://github.com/Bilalyzr/m-d/issues) for the full list.

---

## 🤝 Contributing

Contributions are welcome! Here's how:

1. Fork the project
2. Create your feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m "feat: add amazing feature"`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

Please follow [Conventional Commits](https://www.conventionalcommits.org/).

---

## 📄 License

This project does not currently include a `LICENSE` file in the repository. Add a `LICENSE` file (e.g., MIT) if you intend to distribute it under an open-source license.

---

## 📬 Contact

**Bilal** — Project Author

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/Bilalyzr)

Project Link: [https://github.com/Bilalyzr/m-d](https://github.com/Bilalyzr/m-d)

---

## 🙏 Acknowledgments

- [Google Fonts](https://fonts.google.com/) for *Cormorant Garamond*, *Fraunces*, and *Inter*
- [Spotify](https://open.spotify.com/) for embedded audio playback

<div align="center">

⭐ **If you found this useful, consider giving it a star!** ⭐

</div>
