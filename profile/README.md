<a href="https://paragontweaks.net"><img src="https://raw.githubusercontent.com/Paragon-Tweaks/.github/main/assets/banner.jpg" alt="Paragon Tweaks" width="100%" /></a>

<div align="center">

# Paragon Tweaks

**Free, open-source tools for dual-PC streaming, networking, and Windows PC performance.**

[Website](https://paragontweaks.net) · [PTU](https://paragontweaks.net/utilities) · [X / Twitter](https://x.com/ParagonTweaks) · [YouTube](https://youtube.com/@ParagonTweaks)

</div>

---

We build the tools we wanted for our own gaming and streaming setups, then release them here. Everything we publish is built to stay lightweight, stay out of your way while you play, and ship as a signed Windows installer you can set up in a couple of minutes.

## What We Build

| Focus | Examples |
| :--- | :--- |
| **Streaming** | Native dual-PC OBS capture without a capture card, GPU black-bar crop, low-latency audio routing |
| **Networking** | Local LAN streaming latency, automatic discovery and pairing, wired vs. wireless tuning |
| **PC Performance** | Zero-overhead Windows utilities, audio device locking, FPS and input latency |

## Featured Open-Source Projects

### [Moonlight OBS](https://github.com/Paragon-Tweaks/moonlight-obs)

[![Latest Release](https://img.shields.io/github/v/release/Paragon-Tweaks/moonlight-obs?style=flat-square&color=2ea043&labelColor=111111&label=Release)](https://github.com/Paragon-Tweaks/moonlight-obs/releases/latest)
[![License](https://img.shields.io/badge/License-GPLv3-1f1f1f?style=flat-square&labelColor=111111)](https://github.com/Paragon-Tweaks/moonlight-obs/blob/main/LICENSE)
![OBS Studio](https://img.shields.io/badge/OBS%20Studio-31.1%20%2F%2032%20%2F%2033-1f1f1f?style=flat-square&labelColor=111111)

Stream your Gaming PC straight into OBS Studio on your Streaming PC over your local network with **~3 ms delay**, no capture card, and no extra windows to capture. One signed installer sets up both PCs, auto-installs and GPU-tunes Sunshine via the native **Moonlight OBS Sender** companion app (no browser or SSL prompts), and includes GPU black-bar crop for stretched resolutions.

`C++` · `OBS 31.1 / 32 / 33` · `AV1 / HEVC / H.264` · [Download Latest Release](https://github.com/Paragon-Tweaks/moonlight-obs/releases/latest)

### [Audio Lock](https://github.com/Paragon-Tweaks/audio-lock)

[![Latest Release](https://img.shields.io/github/v/release/Paragon-Tweaks/audio-lock?style=flat-square&color=2ea043&labelColor=111111&label=Release)](https://github.com/Paragon-Tweaks/audio-lock/releases/latest)
[![License](https://img.shields.io/badge/License-GPLv3-1f1f1f?style=flat-square&labelColor=111111)](https://github.com/Paragon-Tweaks/audio-lock/blob/main/LICENSE)
![Binary Size](https://img.shields.io/badge/Binary%20Size-1.49%20MB-1f1f1f?style=flat-square&labelColor=111111)

Lock your default Windows speakers and microphone so Windows and USB headsets stop switching them, mute your mic from the taskbar, turn off hidden Windows sound enhancements, and hot-swap audio profiles. A ~1.49 MB pure Rust app that sits at 0% CPU while you play and installs with no admin or UAC prompt.

`Rust` · `0% CPU` · `No Admin Needed` · `Stream Deck / AutoHotkey Friendly` · [Download Latest Release](https://github.com/Paragon-Tweaks/audio-lock/releases/latest)

## Want the Full Tune-Up?

Our open-source tools each handle one focused job. **[PTU (Paragon Tweaking Utility)](https://paragontweaks.net/utilities)** covers full-system FPS, latency, BIOS, and network tuning across your whole PC: https://paragontweaks.net/utilities.

## Contributing

Found a bug or have an idea? Open an issue on the project's repository. Pull requests are welcome.

---

<div align="center">
<sub>© 2026 Tulantro LLC (Paragon Tweaks)</sub>
</div>