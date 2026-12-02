<p align="center">
  <img src="images/result.jpg" alt="PALAY MIMIC showing a master's before-and-after results" width="820">
</p>

<h1 align="center">PALAY MIMIC</h1>
<p align="center"><b>Master your song with the plugins you already own.</b><br>
A free mastering plugin for Logic Pro, Cubase, FL Studio, LUNA, Pro Tools and Final Cut Pro on macOS, by Palayblay &middot; P Vision Lab</p>

<p align="center">
  <a href="https://pvisionlab.com/#download"><b>&#11015; Download free from pvisionlab.com</b></a> &nbsp;&middot;&nbsp;
  <a href="https://pvisionlab.com/#tour">Take the tour</a> &nbsp;&middot;&nbsp;
  <a href="https://pvisionlab.com/#reviews">Read reviews</a>
</p>

<p align="center"><b>Latest: v1.0.0</b> &middot; now works in six DAWs &middot; <a href="https://github.com/palayblay/PALAY-MIMIC/releases/latest">release notes</a></p>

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
| Final Cut Pro | Audio Unit (Effects › Audio) | A compound clip of your whole mix | An Audio Unit preset in every plugin |

Tested in Logic Pro, Cubase, FL Studio, LUNA and Pro Tools. MIMIC isn't AAX yet, so Pro Tools needs a wrapper plugin.

## Still learning

MIMIC is still learning. So far only **Afrobeats & Highlife** has been trained on real songs. The other genres are starting points until they're trained, so for the best results right now, load a reference track of a song you like. Your reviews help decide which genre gets trained next.

## Get it

- **Download:** [pvisionlab.com](https://pvisionlab.com/#download), free. Register for update emails or download as a guest.
- **System:** macOS (Apple silicon and Intel). Audio Unit, VST3 and Standalone. Logic Pro, Cubase, FL Studio, LUNA, Pro Tools and Final Cut Pro.
- **Needs:** your own EQ, compressor and limiter plugins.

Only download MIMIC from pvisionlab.com. To check your copy, run `shasum -a 256 ~/Downloads/"PALAY MIMIC 1.0.0.zip"` in Terminal; it must print:

`2d23927a49ab43fbb7cbbf5eaebecd71cb2ee9d251e0bc513286872733ab6bd2`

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
