<p align="center"><img src="media/banner.jpg" alt="Signal Academy" width="880"></p>

<p align="center"><b>Learn how radio really works, by using it.</b><br>A free story game for Windows. Plays offline.<br><sub>13+ · Parental guidance</sub></p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ Download for Windows</b></a> ·
  <a href="#what-you-do">What you do</a> ·
  <a href="#signal-lab">Signal Lab</a> ·
  <a href="#install">Install</a> ·
  <a href="README.id.md">Bahasa Indonesia</a>
</p>

<p align="center"><a href="media/teaser.mp4"><img src="media/teaser.gif" alt="Watch the teaser" width="760"></a><br><sub>Click to watch the teaser with sound (85 seconds).</sub></p>

Every night at eleven, someone sends Morse code on 7.777 MHz. Nobody on Gema Island knows who. You arrive on the evening ferry as a new cadet at a small radio academy, and you start by learning to listen.

Every signal in the story is computed the way real signals behave: distance, terrain, antennas, noise, and weather all matter. What you learn carries over to real equipment.

## What you do

| | |
|---|---|
| **Listen** | Tune receivers, read a spectrum and waterfall, copy Morse code |
| **Track** | Point antennas, find hidden transmitters, follow satellites, read radar |
| **Decode** | Turn bursts into bits, and bits into messages. Break classic ciphers |
| **Choose a side** | Red Cell tests networks with written permission. Blue Cell finds them first |

Six semesters, 54 lessons, day and night, storms that take the repeater down, and one ghost signal.

<table>
<tr><td><img src="docs/screenshots/island.jpg" alt="Gema Island at sunset"></td><td><img src="docs/screenshots/antenna.jpg" alt="Searching with a handheld Yagi antenna"></td></tr>
<tr><td><img src="docs/screenshots/receiver.jpg" alt="The classroom receiver console"></td><td><img src="docs/screenshots/radar.jpg" alt="The harbour radar screen"></td></tr>
<tr><td><img src="docs/screenshots/lab-aircraft.jpg" alt="Signal Lab: demo aircraft on the offline map"></td><td><img src="docs/screenshots/lab-digital.jpg" alt="Signal Lab: digital radio"></td></tr>
</table>

## Signal Lab

A separate workbench on the title screen, outside the story. Every tab has a built-in demo, so you don't need any hardware. If you own an **RTL-SDR** or a **HackRF / PortaPack**, connect it and use real signals:

- Receiver with spectrum, waterfall, recording, and a "what is this signal?" helper
- Aircraft (ADS-B), ships (AIS), APRS, and GPS on an offline map
- SSTV pictures, sensors, and digital radio identification
- Class mode for teachers: every student gets a different signal, and scores come back as short codes

Things to know:

- **Listening rules differ by country.** With real hardware the Lab plays sound only in broadcast, amateur, and CB bands. Voices and caller names of digital radio stay closed outside the amateur bands.
- **Transmitting** works only with a HackRF, only in amateur bands and 2.4 GHz, and only after you press Send. You need a licence for that, and you are responsible for what you transmit.
- This public version can't open DMR, YSF, NXDN, or dPMR voice, because patents on their voice codec may still be in force. It still recognizes them. D-STAR and P25 voice works in the amateur bands.

## Install

1. Open [Releases](../../releases/latest) and download `Signal-Academy-0.111.0-setup.exe`.
2. Run it. It installs for your account only and doesn't need administrator rights.
3. The installer isn't signed yet, so Windows may show **"Windows protected your PC"**. Choose **More info → Run anyway**. If your computer blocks it completely, Smart App Control is on.

To check that the download is intact, compare its SHA-256 with [`SHA256SUMS.txt`](SHA256SUMS.txt):

```powershell
Get-FileHash .\Signal-Academy-0.111.0-setup.exe
```

| | |
|---|---|
| **System** | Windows 10 or 11, 64-bit |
| **Graphics** | Any graphics chip from recent years. Turn off *Realistic graphics* in Settings if it stutters |
| **Internet** | Only during installation, and only if WebView2 is missing |
| **Signal Lab hardware** | Optional. An RTL-SDR needs the WinUSB driver, installed once with [Zadig](https://zadig.akeo.ie). A PortaPack only needs its HackRF menu open |

Your progress stays on your computer, with backups in `Documents\Signal Academy\Cadangan`.

## Questions

**Which languages?** English and Indonesian. Change it in *Settings › Language*.

**Is it really free?** Yes. No account, ads, or purchases.

**Is the source code here?** No. This page holds the game itself, its licence, and news. See [LICENSE](LICENSE.md).

**Can I use it in class?** Yes, on as many computers as you like. The [Signal Lab guide](docs/Panduan_Lab_Sinyal.pdf) for teachers and students is in Indonesian.

**What age is it for?** 13 and over, with parental guidance.

**Found a bug?** [Open an issue](../../issues/new/choose). Say what you did, what happened, and the version shown on the title screen.

## Credits

Made by Brian Nasywa Rayhan (YG3BSM) · [GitHub](https://github.com/briannasywa)

Narrator and character voices are AI-generated from written descriptions, not recordings of real people. Music and sound effects are synthesized. Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors. Everything else used is listed in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

All names, callsigns, ships, and places in the story are fictional.

[Licence](LICENSE.md) · [Privacy](PRIVACY.md) · [Changelog](CHANGELOG.md)
