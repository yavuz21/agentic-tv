<div align="center">

# Agentic TV

**AI-Powered Voice Assistant, Smart Media Hub & Modern Neo-HUD Launcher for Android TV**

**🇬🇧 English** · [🇹🇷 Türkçe](README.tr.md)

[![Latest Release](https://img.shields.io/github/v/release/yavuz21/agentic-tv?style=for-the-badge&color=38bdf8)](https://github.com/yavuz21/agentic-tv/releases/latest)
[![Platform](https://img.shields.io/badge/Android%20TV-11%E2%80%9314%2B-0f172a?style=for-the-badge&logo=android)](https://github.com/yavuz21/agentic-tv/releases/latest)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/muratyavuzakarsu)

<br/>

![Agentic TV Home Screen](screenshots/home.png)

</div>

---

> **Distribution Notice:** This public repository hosts official Android TV **APK Releases** and automatic **OTA updates** only. Source code is not published in this repository.

## Download & Installation

1. Download **`AgenticTVLauncher.apk`** from the [Latest Release (v4.0)](https://github.com/yavuz21/agentic-tv/releases/latest).
2. Install it on your Android TV / Google TV device (via USB drive, Send Files to TV, or ADB).
3. Launch **Agentic TV** and grant the requested permissions (Microphone, Overlay, Camera, and Accessibility for on-screen AI control).
4. **Automatic OTA Updates:** Once installed, open `Settings → Home Settings → Updates` to check, verify, and install future releases directly on your TV.

---

## How `"Hey Friday"` Works (Microphone & Remote Control)

Agentic TV supports both **hands-free voice wake** and **TV remote control** depending on your TV hardware:

| TV Hardware | How Friday Activates |
| :--- | :--- |
| **USB Webcam (with mic), USB Microphone, or Built-in TV Far-Field Microphone** | **Hands-Free `"Hey Friday"`:** Always-on offline wake-word detection listens continuously in the background. Just say **`"Hey Friday"`** from across the room — no remote needed. *(A connected USB webcam also enables Live Camera, motion/face wake, and USB DVR.)* |
| **No Built-in / USB Microphone (Standard Voice Remote Only)** | **Remote Control Activation:** Because Bluetooth TV remotes only turn on their microphone when pressed, hands-free `"Hey Friday"` wake-word is unavailable without a TV/USB mic. Instead, press your **remote's Assistant / Microphone button** to launch Friday and speak your command. |

> **Tip for Remote Users:** Open `Settings → AI Assistant`, turn on **Remote Assistant Button**, and select **Agentic TV** under **Default Assistant App** so your remote's microphone button launches Friday directly.

---

## What Is an API Key & AI Setup Guide

### What Is an API Key?
An **API key** is a personal access token provided by an AI service (such as Google Gemini, OpenRouter, OpenAI, Anthropic Claude, Groq, or DeepSeek). It lets **Agentic TV** connect directly from your television to your chosen AI model to answer questions, control your TV, and create live Bento cards.

- **Private & Direct:** Your API key is stored **locally on your TV only** and sent directly to your chosen AI provider — there is no middleman Agentic TV server.
- **Free & Paid Options:** Several providers (such as **Google AI Studio / Gemini**, **OpenRouter** free models, and **Groq**) offer generous free tiers to get started.
- **No API Key Needed (Local AI):** If you run **Ollama**, **LM Studio**, **llama.cpp**, or **vLLM** on a PC on your home network, you can connect locally without any cloud API key.

### Step-by-Step AI Setup
1. **Get an API Key** from your preferred provider:
   - **Google Gemini:** [aistudio.google.com/apikey](https://aistudio.google.com/apikey)
   - **OpenRouter** *(access to 100+ models including free ones)*: [openrouter.ai/keys](https://openrouter.ai/keys)
   - **OpenAI:** [platform.openai.com/api-keys](https://platform.openai.com/api-keys)
   - **Anthropic Claude:** [console.anthropic.com](https://console.anthropic.com)
   - **Groq / DeepSeek:** [console.groq.com](https://console.groq.com) · [platform.deepseek.com](https://platform.deepseek.com)
2. On your TV, open **`Settings → AI Assistant`**.
3. Choose your **AI Provider** and select the **Model** you want to use.
4. Enter your key in either of two ways:
   - **Phone QR Setup (Recommended):** Select **`Configure AI / Local Server (QR)`**, scan the QR code with your phone (on the same Wi-Fi network), paste your API key or local server URL, and tap Save.
   - **Manual Entry:** Select **`Enter Server URL / API Key Manually`** using the TV keyboard.
5. Make sure **Voice Assistant** is **On**, then say **`"Hey Friday"`** (with USB/built-in mic) or press your **remote's Assistant button** to start talking!

---

## Screenshots

### Unified Control Center & Home Settings
Frosted mid-dark **Agentic Slate Neo-HUD** panels over adaptive 1080p wallpapers with automatic accent tinting and D-Pad focus highlights.

| Control Center | Home Settings |
| :---: | :---: |
| ![Control Center](screenshots/control-center.png) | ![Home Settings](screenshots/home-settings.png) |

### Categorized AI Assistant Settings
Clean grouped sections with live microphone telemetry, status pills, QR setup, and zero clutter.

![AI Assistant Settings](screenshots/ai-assistant.png)

---

## Key Features

### Multi-Provider AI & Hands-Free Voice (`"Hey Friday"`)
- **Any AI Provider or Local Server:** Works with Google Gemini, OpenAI, Anthropic Claude, OpenRouter, Groq, DeepSeek, and local LLM servers (Ollama, LM Studio, llama.cpp, vLLM).
- **Phone QR or Manual Setup:** Scan a QR code from your phone to enter API keys, local URLs, MCP servers, IP cameras, or `.ics` calendars.
- **Realtime Speech-to-Speech Mode:** Low-latency live voice conversations on supported providers.
- **Offline Wake Word & Instant Stop:** On-device Sherpa-ONNX `"Hey Friday"` wake engine, software echo cancellation (AEC), mic diagnostics, and instant `"Stop"` / `"Dur"` interruption.
- **16 Animated Voice Overlay Skins:** Defaults to *J.A.R.V.I.S. / Friday HUD* with real-time speech transcript streaming.

### Smart TV & Foreground App Control
- **Live TV Channel Control:** Switch to the next/previous channel, jump directly to a channel number (e.g. *"Open channel 33"*), or tune by channel name.
- **Direct YouTube Playback:** Ask for any song, artist, or video and play it immediately on YouTube or SmartTube instead of stopping at search results.
- **On-Screen AI Click & Skip-Ad:** Uses Android Accessibility on demand to skip ads/intros (*"Skip ad"*) or click visible buttons inside open apps.
- **Optional Screen-Off Voice Wake:** Wake the TV screen from standby with `"Hey Friday"` (off by default, toggleable in AI settings).

### Bento Home Cards, Cameras, Media & Family Hub
- **Live Bento AI Cards:** Live sports scores, gold/FX/crypto markets, weather, and AI-generated interactive HTML5 widgets right on the home screen.
- **Live Camera Wall & Low-RAM USB DVR:** Auto-displays connected TV USB webcams plus up to 12 network cameras, optional `:8788` MJPEG LAN stream, motion/face wake, and toggleable rolling USB drive DVR recording.
- **Media, Calendar & Alarms:** Full-screen *Now Playing* with synced lyrics & DLNA/UPnP browser, Family Calendar (Month/Week/Day with national & religious holidays and `.ics` feeds), and offline sunrise alarms & timers.
- **MCP Server Support:** Connect external Streamable HTTP Model Context Protocol (MCP) servers and Home Assistant tools.

---

## Support the Project

If you enjoy **Agentic TV** and want to support ongoing development, you can buy me a coffee! ☕

<div align="center">

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support%20Agentic%20TV-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/muratyavuzakarsu)

**https://buymeacoffee.com/muratyavuzakarsu**

</div>
