<p align="center">
  <img src="images/result.jpg" alt="PALAY MIMIC showing a master's before-and-after results" width="820">
</p>

<h1 align="center">PALAY MIMIC</h1>
<p align="center"><b>Master your song with the plugins you already own.</b><br>
A free mastering plugin for Logic Pro, Cubase, FL Studio, LUNA and Pro Tools on macOS, and VST3 apps on Windows, by Palayblay &middot; P Vision Lab</p>

<p align="center">
  <a href="https://pvisionlab.com/#download"><b>&#11015; Download free from pvisionlab.com</b></a> &nbsp;&middot;&nbsp;
  <a href="https://pvisionlab.com/#tour">Take the tour</a> &nbsp;&middot;&nbsp;
  <a href="https://pvisionlab.com/#reviews">Read reviews</a>
</p>

<p align="center"><b>Latest: v1.0.2</b> &middot; macOS and Windows &middot; update notices every time it opens &middot; <a href="https://github.com/palayblay/PALAY-MIMIC/releases/latest">release notes</a></p>

---

## What it does

PALAY MIMIC listens to your mix, builds a mastering chain from **your own** FabFilter, iZotope Ozone, Waves, UAD and Apple plugins, tunes every setting by measurement, and tells you what it did and why.

- **Hears what's missing.** Loudness (LUFS), peak, dynamics, stereo width and tonal balance, explained in plain words.
- **Uses your plugins.** Corrective EQ, compressor, tonal EQ, saturation, stereo, clipper and limiter, chosen from what's installed on your Mac.
- **Nothing is guessed.** Every value is read back from the plugin and checked by measuring the audio.
- **Fair comparisons.** ORIGINAL / MASTER / REFERENCE at the same loudness, plus A/B between two masters.
- **Safe peaks.** True-peak limiting keeps the master under &minus;1 dBTP.
- **Export to DAW.** The finished chain moves onto your DAW's own master inserts with all its settings.

The AI recommends. You decide.

## Screenshots

| Analyse | Plan |
|---|---|
| ![ANALYSE page: live readouts and tonal balance](images/analyse.jpg) | ![PLAN page: the chain MIMIC recommends](images/plan.jpg) |
| **Chain** | **Export to DAW** |
| ![CHAIN page: your plugins and the mastering style](images/chain.jpg) | ![MIMIC handed off after export to Logic](images/handoff.jpg) |

## Works in

| App | Load MIMIC as | Put it on | Export to DAW gives you |
|---|---|---|---|
| Logic Pro | Audio Unit | Stereo Out | One channel strip setting: every plugin in one click |
| Cubase | VST3 | Stereo Out | A VST3 preset in every plugin |
| FL Studio | VST3 (or AU) | Master mixer track | A VST3 preset in every plugin |
| LUNA | Audio Unit | Mix bus | An Audio Unit preset in every plugin |
| Pro Tools | Inside a VST3 / AU wrapper plugin | The master fader's inserts | A preset in every plugin, in the same wrapper |

Tested in Logic Pro, Cubase, FL Studio, LUNA and Pro Tools on macOS. MIMIC isn't AAX yet, so Pro Tools needs a wrapper plugin.

**On Windows (new):** MIMIC is a VST3 (plus a standalone app) for Cubase, FL Studio, Studio One, Ableton Live, Reaper and other VST3 apps.

## Still learning

MIMIC is still learning. So far only **Afrobeats & Highlife** has been trained on real songs. The other genres are starting points until they're trained, so for the best results right now, load a reference track of a song you like. Your reviews help decide which genre gets trained next.

## Get it

- **Download:** [pvisionlab.com](https://pvisionlab.com/#download), free. Register for update emails or download as a guest.
- **macOS:** Apple silicon and Intel. Audio Unit, VST3 and Standalone. Logic Pro, Cubase, FL Studio, LUNA and Pro Tools.
- **Windows (new):** Windows 10 or 11. VST3 and Standalone. The installer isn't code-signed yet: if Windows says "Windows protected your PC", click **More info › Run anyway**.
- **Updates:** every time MIMIC opens, it checks pvisionlab.com and shows a small bar when a new version is ready.
- **Needs:** your own EQ, compressor and limiter plugins.

Only download MIMIC from pvisionlab.com or this page's [Releases](https://github.com/palayblay/PALAY-MIMIC/releases/latest). To check your copy (files downloaded from GitHub Releases are named `PALAY.MIMIC.1.0.2.zip` and `PALAY.MIMIC.1.0.2.Windows.zip`; use those names in the commands):

- **Mac** (Terminal): `shasum -a 256 ~/Downloads/"PALAY MIMIC 1.0.2.zip"` must print `cc5f1009d34f55a57c1243ca71bf788f0cd2f27a4ade9bac57fb005d9d34090e`
- **Windows** (PowerShell): `Get-FileHash "$HOME\Downloads\PALAY MIMIC 1.0.2 Windows.zip"` must show `36755E5BE26768F44695C40599A94AE3A068C063F7DCAA4D921EB58EA6E3FD27`

## Support the project

MIMIC is free. If it saves you time, you can give **$1 to $10** (paid in Ghana cedis by card, Mobile Money, Apple Pay or Google Pay) at [pvisionlab.com/#support](https://pvisionlab.com/#support). It helps train more genres and build the next plugins.

## Feedback

- Tried it? [Leave a review](https://pvisionlab.com/#reviews).
- Found a bug or want a feature? [Open an issue](../../issues) on this page.
- Questions: palayblaymusic@gmail.com

## About

<img src="images/palayblay.jpg" alt="Edward Agyaful (Palayblay)" width="180" align="left" style="margin-right:16px">

Made by **Edward Agyaful (Palayblay)**, an artist from Ghana, at **P Vision Lab**: plugins for music and video that do the slow, technical work so you can finish faster.

*"I created PALAY MIMIC to help people work faster. MIMIC does the heavy lifting with the plugins you already trust, and you stay in control of every choice."*

[pvisionlab.com](https://pvisionlab.com) &middot; palayblaymusic@gmail.com

<br clear="left">

---

<sub>PALAY MIMIC is closed-source software. This page shows the product and collects feedback; the source code is not published. &copy; 2026 P Vision Lab. All rights reserved. Product names of third-party plugins belong to their owners.</sub>
