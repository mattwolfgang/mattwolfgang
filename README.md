**I'm a retired legal IT exec who now spends my time building web apps, plugins, and hardware tools, and playing with local AI.** My recent projects [extend Omarchy](https://plugins.omarchy.org/?q=Mattwolfgang). I live with my wife and two cats in a holler in the Arkansas Ozarks.

<br>

I cut my teeth on TI Extended BASIC as a kid and wrote plenty of scripts and simple Python apps during my career, but AI has opened up a whole new world of software development for me. Over the last six months I've been cutting back on frontier model tokens by running local LLMs on dual AMD Radeon AI Pro R9700 GPUs, and I've used both to contribute to free and open-source software for the first time in my life. I've also been playing a lot of Magic: The Gathering (Pauper, Pioneer).

---

## 🛡️ Security tools

| Project | What it does |
| --- | --- |
| [**omarchy-plugin-guard**](https://github.com/mattwolfgang/omarchy-plugin-guard) | Checks Omarchy plugins before you install or update them, using static checks plus a review by a local model or the Claude, Codex, or Grok CLI. [Verified on the Omarchy plugin marketplace](https://plugins.omarchy.org/plugin.html?id=io.github.mattwolfgang.plugin-guard). |
| [**aur-install-guard**](https://github.com/mattwolfgang/aur-install-guard) | Warns you and asks for confirmation before `yay` installs anything from the AUR. |
| [**fixed-location**](https://github.com/mattwolfgang/fixed-location) | A Chromium/Brave extension that gives websites a fixed location you set yourself, handy for those of us in remote areas. [Install it from the Chrome Web Store](https://chromewebstore.google.com/detail/fixed-location/dlogmffalbijbddhgamipocehkemiknc). |

## 🧩 Omarchy plugins & widgets

| Project | What it does |
| --- | --- |
| [**omarchy-clock (plus)**](https://github.com/mattwolfgang/omarchy-clock) | Clock Plus: replaces Omarchy's clock and adds timers, alarms, and a stopwatch to the calendar popup. [Published on the marketplace](https://plugins.omarchy.org/plugin.html?id=io.github.mattwolfgang.clock). |
| [**omarchy-ambient-weather**](https://github.com/mattwolfgang/omarchy-ambient-weather) | Puts readings from an Ambient Weather station and the NWS forecast in the Omarchy bar. [Published on the marketplace](https://plugins.omarchy.org/plugin.html?id=io.github.mattwolfgang.ambient-weather). |
| [**omarchy-audio-clip**](https://github.com/mattwolfgang/omarchy-audio-clip) | Audio Clip Recorder: record WAV audio clips from your microphone with a bar button, indicators-group entry, or keybinding. [Published on the marketplace](https://plugins.omarchy.org/plugin.html?id=io.github.mattwolfgang.audio-clip-recorder). |
| [**simple-cliamp-bar-controls**](https://github.com/mattwolfgang/simple-cliamp-bar-controls) | Previous, play/pause, and next buttons for cliamp, with now-playing details when you hover. [Published on the marketplace](https://plugins.omarchy.org/plugin.html?id=io.github.mattwolfgang.simple-cliamp-bar-controls). |
| [**omarchy-audio-all-inputs**](https://github.com/mattwolfgang/omarchy-audio-all-inputs) | Drop-in replacement for Omarchy's audio panel that lists all PipeWire inputs regardless of jack detection, with inline enable and Mic/Line switching. |
| [**omarchy-network**](https://github.com/mattwolfgang/omarchy-network) | Network Plus: drop-in replacement for Omarchy's network panel adding mobile broadband (WWAN) support while [omacom/omarchy#15380](https://github.com/omacom/omarchy/pull/15380) is open. |
| [**talkback**](https://github.com/mattwolfgang/talkback) | Choose the local voice (Kokoro or Piper) that reads your coding agents' replies aloud, with per-agent toggles and 50 Omarchy languages. |

## 🖨️ Hardware

| Project | What it does |
| --- | --- |
| [**omascan**](https://github.com/mattwolfgang/omascan) | A Linux TUI app for the Ricoh/Fujitsu fi-8170 scanner over USB or the network, with no vendor driver needed. Includes presets for Letter, Legal, A4, and trading cards. |

## 🤝 Contributions upstream

- **[omacom/omarchy](https://github.com/omacom/omarchy):** Show mobile broadband modems in the network panel ([#15380](https://github.com/omacom/omarchy/pull/15380)), and show media keys by their printed names in the keybindings menu ([#14202](https://github.com/omacom/omarchy/pull/14202))
- **[omacom/omarchy-pkgs](https://github.com/omacom/omarchy-pkgs):** Front and rear camera support for the Dell Latitude 7320, including the camera power and privacy indicator ([#787](https://github.com/omacom/omarchy-pkgs/pull/787), [#790](https://github.com/omacom/omarchy-pkgs/pull/790)), plus packaging for omascan, talkback, and piper-tts
- **[DL6ER/labelburg](https://github.com/DL6ER/labelburg)** (formerly `brother_ql_web`): Fixed reading printer status on the Brother QL-1100 ([#112](https://github.com/DL6ER/labelburg/pull/112), merged)
- **[wesleygrimes/omafire](https://github.com/wesleygrimes/omafire):** Fixed the campfire's background at fractional display scales ([#3](https://github.com/wesleygrimes/omafire/pull/3), merged)
- **[tomdavenport/cam-stream](https://github.com/tomdavenport/cam-stream):** Fixed cameras being wrongly reported as busy when using V4L2 loopback ([#12](https://github.com/tomdavenport/cam-stream/pull/12))

---

<sub>Find me on [X](https://x.com/mattwolfgang).</sub>
