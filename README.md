<div align="center">

<img src="sonicBanner.png" alt="CaptchaSonic" width="700">

# CaptchaSonic — AI-Powered CAPTCHA Solver

### Browser Extension · RPA Integration · Web Unlocker

[![Version](https://img.shields.io/badge/version-v0.4.1-blue?style=for-the-badge)](https://github.com/Captcha-Sonic/CaptchaSonic-Extension/releases)
[![License: Proprietary](https://img.shields.io/badge/license-Proprietary-lightgrey?style=for-the-badge)](Licence)
[![Chrome](https://img.shields.io/badge/Chrome-Extension-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://github.com/Captcha-Sonic/CaptchaSonic-Extension/releases)
[![Firefox](https://img.shields.io/badge/Firefox-Add--on-FF7139?style=for-the-badge&logo=firefoxbrowser&logoColor=white)](https://github.com/Captcha-Sonic/CaptchaSonic-Extension/releases)
[![Edge](https://img.shields.io/badge/Edge-Extension-0078D7?style=for-the-badge&logo=microsoftedge&logoColor=white)](https://github.com/Captcha-Sonic/CaptchaSonic-Extension/releases)

**Automatically solve CAPTCHAs using cutting-edge AI — no manual intervention needed.**

[📥 Download v0.4.1](https://github.com/Captcha-Sonic/CaptchaSonic-Extension/releases) · [🌐 Website](https://captchasonic.com) · [📊 Dashboard](https://my.captchasonic.com) · [💬 Discord](https://discord.captchasonic.com) · [✈️ Telegram](https://telegram.captchasonic.com)

</div>

---

## 🚀 What's New in v0.4.1

- 🎧 **reCAPTCHA v2 audio solving**: audio challenges now use CaptchaSonic's new audio task. Choose **Audio** in the popup to use it
- 🔀 **Switch at any time**: changing between Recognition and Audio also switches a challenge that is already open
- 🐛 **Fixed endless page loading**: pages no longer keep showing as loading after a solver starts

<details>
<summary><strong>Added in v0.4.0</strong></summary>

- ⏱️ Click, drag, solve and submit delays for each CAPTCHA provider
- ⚡ Settings apply right away, with no page reload
- 🧩 New **Slide** provider in the popup
- 🪶 Solvers load only on pages that have a supported CAPTCHA
- 🎨 Refreshed popup and settings page, with clearer API key and balance errors

</details>

See all versions on the [Releases page](https://github.com/Captcha-Sonic/CaptchaSonic-Extension/releases).

---

## ✅ Supported CAPTCHA Types

| CAPTCHA Type | Status | Notes |
|:---|:---:|:---|
| **PopularCaptcha** (Image / Grid / BBox / Multi) | ✅ Supported | Full challenge-type coverage |
| **reCAPTCHA v2** (Visible & Invisible) | ✅ Supported | Checkbox, image and audio challenges |
| **AWS WAF CAPTCHA** | ✅ Supported | Puzzle-based challenges |
| **Geetest v3** (Slide / Click) | ✅ Supported | Multiple challenge modes |
| **Geetest v4** (Slide) | ✅ Supported | Adaptive slide solving |
| **BLS OCR / Text CAPTCHA** | ✅ Supported | Optical character recognition |
| **mtCaptcha** | ✅ Supported | Interactive widget solving |
| **CaptchaFox** | ✅ Supported | Widget auto-solve |
| **Tencent CAPTCHA** | ✅ Supported | Slide & puzzle challenges |
| **TikTok CAPTCHA** | ✅ Supported | Slide, circle, and click types |
| **Prosopo / Procaptcha** | ✅ Supported | PoW-based challenges |
| **Binance CAPTCHA** | ✅ Supported | Custom puzzle challenges |
| **Text CAPTCHAs (OCR)** | ✅ Supported | On configured sites; add your own in Captcha config |
| **Slide CAPTCHAs** | ✅ Supported | On configured sites; add your own in Captcha config |

---

## ⚡ Key Features

- **🤖 AI-Powered Solving** — Leverages advanced AI models for high-accuracy CAPTCHA resolution
- **🔌 Simple Setup** — Add your API key once, and supported CAPTCHAs are solved automatically
- **🌐 Multi-Browser Support** — Chrome, Firefox, Edge, Brave, and all Chromium-based browsers
- **📱 Mobile Compatible** — Touch event simulation for mobile browser environments
- **⚙️ Per-CAPTCHA Settings** — Turn each provider on or off and set its own delays
- **🔐 Signed Requests** — Requests to the API are signed with a built-in WASM module
- **🎨 Light & Dark Mode** — The popup follows your system theme
- **🌍 25 Languages** — Choose the language in the popup
- **📊 Analytics Dashboard** — Track solve rates, usage, and performance at [my.captchasonic.com](https://my.captchasonic.com)
- **🚫 Blocked Websites** — Choose sites where CaptchaSonic should not run
- **🔄 Auto-Retry Logic** — Smart retry with countdown notifications on transient failures

---

## 📥 Installation

### Download from Releases (Recommended)

1. Download the latest release for your browser from the [Releases Page](https://github.com/Captcha-Sonic/CaptchaSonic-Extension/releases).
2. Follow the guide for your browser:
   - 🟢 **Chrome / Brave / Edge:** [Chrome Installation Guide](https://github.com/Captcha-Sonic/CaptchaSonic-Extension/blob/main/how_to_Install_Zip_Chrome_Extension_Guide.md)
   - 🟠 **Firefox:** [Firefox Installation Guide](https://github.com/Captcha-Sonic/CaptchaSonic-Extension/blob/main/how_to_Install_Zip_Chrome_Extension_Guide.md#loading-extensions-in-mozilla-firefox)

---

## ⚡ How to Use

1. **Install** the CaptchaSonic extension in your browser.
2. **Get your API key** from the [dashboard](https://my.captchasonic.com) and paste it into the popup.
3. **Visit** any webpage with a supported CAPTCHA.
4. **Relax**: CaptchaSonic detects and solves the CAPTCHA automatically.

> No manual clicking, no tokens to copy — it just works.

---

## 🏗️ Architecture

```
captchasonic-extension/
├── entrypoints/           # Content scripts for each CAPTCHA type
│   ├── background.js      # Service worker (task routing, API calls)
│   ├── popup/             # Extension popup UI (SolidJS + Tailwind)
│   ├── options/           # Settings page
│   └── *.content.js       # Per-CAPTCHA detection & solving logic
├── src/
│   ├── tools/             # Shared utilities (DOM, canvas, drag simulation)
│   ├── integrity.js       # WASM-based request signing
│   └── proto/             # Protobuf definitions
├── public/
│   ├── icons/             # Extension icons
│   ├── _locales/          # i18n strings
```

**Tech Stack:** WXT Framework · SolidJS · Tailwind CSS v4 · AssemblyScript / WASM · Protobuf

---

## 🔗 Links

| Resource | URL |
|:---|:---|
| 🌐 Homepage | [captchasonic.com](https://captchasonic.com) |
| 📊 Dashboard & Pricing | [my.captchasonic.com](https://my.captchasonic.com) |
| 💬 Discord Community | [discord.captchasonic.com](https://discord.captchasonic.com) |
| ✈️ Telegram | [telegram.captchasonic.com](https://telegram.captchasonic.com) |
| 📥 Releases | [GitHub Releases](https://github.com/Captcha-Sonic/CaptchaSonic-Extension/releases) |

---

## 💡 FAQ

<details>
<summary><strong>Is CaptchaSonic free to use?</strong></summary>

The extension is free to install. Solving uses your CaptchaSonic balance or plan. See prices on the [dashboard](https://my.captchasonic.com).
</details>

<details>
<summary><strong>Which browsers are supported?</strong></summary>

Chrome, Firefox, Edge, Brave, Opera, and any Chromium-based browser. The extension ships with MV3 for Chrome/Edge and MV2 for Firefox.
</details>

<details>
<summary><strong>How accurate is the CAPTCHA solving?</strong></summary>

CaptchaSonic uses advanced AI vision models to achieve high solve rates. Accuracy varies by CAPTCHA type — popularCaptcha and reCAPTCHA typically see 90%+ success rates.
</details>

<details>
<summary><strong>Can I suggest new CAPTCHA types or features?</strong></summary>

Absolutely! Open an issue in this repository or reach out on [Discord](https://discord.captchasonic.com) or [Telegram](https://telegram.captchasonic.com).
</details>

---

## 🧑‍💻 Feedback

Found a bug or a CAPTCHA that isn't solved? [Open an issue](https://github.com/Captcha-Sonic/CaptchaSonic-Extension/issues) with your browser, the CaptchaSonic version and the page where it happened.

---

## 📄 License

CaptchaSonic is proprietary software. See the [Licence](Licence) file for the terms.

---

<div align="center">

<img src="popup-v0.4.1.png" alt="CaptchaSonic popup in dark mode, and in light mode with the reCAPTCHA Recognition and Audio options open" width="700">

### ⚡ Try CaptchaSonic today — AI CAPTCHA solving, zero hassle.

[Download v0.4.1](https://github.com/Captcha-Sonic/CaptchaSonic-Extension/releases) · [Get Started](https://captchasonic.com)

</div>
