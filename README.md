<div align="center">
  <img src="pics/icon.png" width="88" height="88" alt="">
  <h1>PC Dashcam</h1>
  <p><b>A dashcam for your PC.</b><br>It notes what every app does, all day long. Go back to any minute and see what happened.</p>
  <p><a href="https://github.com/rohzzn/pcdashcam/releases/latest/download/PCDashcam.exe"><b>Download for Windows</b></a> &nbsp;&nbsp;&nbsp; <a href="#linux"><b>Download for Linux</b></a></p>
  <img src="pics/timeline.png" alt="The Timeline page: at 14:40 the PC slowed down because OneDrive kept the disk busy, while Word was in front.">
</div>

## Download

### Windows

[**PCDashcam.exe**](https://github.com/rohzzn/pcdashcam/releases/latest/download/PCDashcam.exe), 8 MB, for Windows 10 and 11. Open it and press Start.

Windows may warn you that it does not know this file, because the file has no paid signature. To be sure you have the real one, compare the output of `Get-FileHash PCDashcam.exe` with [SHA256SUMS.txt](https://github.com/rohzzn/pcdashcam/releases/latest/download/SHA256SUMS.txt).

### Linux

6 to 9 MB:

| | Intel and AMD | ARM |
|---|---|---|
| Debian, Ubuntu, Mint | [.deb](https://github.com/rohzzn/pcdashcam/releases/latest/download/pc-dashcam-x64.deb) | [.deb](https://github.com/rohzzn/pcdashcam/releases/latest/download/pc-dashcam-arm64.deb) |
| Fedora, openSUSE | [.rpm](https://github.com/rohzzn/pcdashcam/releases/latest/download/pc-dashcam-x64.rpm) | [.rpm](https://github.com/rohzzn/pcdashcam/releases/latest/download/pc-dashcam-arm64.rpm) |
| All others | [.tar.gz](https://github.com/rohzzn/pcdashcam/releases/latest/download/pc-dashcam-x64.tar.gz) | [.tar.gz](https://github.com/rohzzn/pcdashcam/releases/latest/download/pc-dashcam-arm64.tar.gz) |

Double-click the .deb or .rpm to install it. On Ubuntu 24.04, right-click it instead and pick **Open With…**, **App Center**. Or use one line, on any distribution that has `curl`:

```sh
curl -fsSL https://github.com/rohzzn/pcdashcam/releases/latest/download/install.sh | sh
```

## What it shows

- **Timeline:** which app was in front, what ran behind it, and everything that happened.
- **Apps:** processor, memory, disk, graphics and internet of every app, now and at any minute before.
- **Performance:** what kept the PC busy, down to the app.
- **Network:** how much internet each app used, and every connection with its company and city.
- **Startup:** what starts by itself, and how much work that is.
- **Crashes:** what crashed, and which part failed.
- **Privacy:** who uses the camera and the microphone, live. The icon by the clock shows it too.

In the background it takes about 10 MB of memory and 0.1% of the processor, measured over three days on one Windows PC with 8 cores.

## What it never records

Your screen, what you type, your files, the titles of your windows and the web pages you visit. What it does record stays on your PC. There is no account, no advertising and no tracking.

Once a day it asks GitHub for a new version, until you turn that off. It looks up names and places of servers only after you turn that on.

## Good to know on Linux

- This version is new. If something looks wrong, please [report it](https://github.com/rohzzn/pcdashcam/issues).
- On GNOME, sign out once after the first start. From then on it knows which app is in front.
- Blocking the internet works for Flatpak and Snap apps.
- GNOME has no place for icons by the clock unless you add one. Ubuntu comes with it.

## Remove it

- **Windows:** Settings, Apps, like any other app.
- **Linux:** `sudo apt remove pc-dashcam` or `sudo dnf remove pc-dashcam`. After the one line or the .tar.gz: `pc-dashcam --uninstall`.

A Linux package leaves your recording where it is. Delete it in the app first, under Settings, Privacy.

## Questions

Open an [issue](https://github.com/rohzzn/pcdashcam/issues). This project holds the downloads, not the source code.

PC Dashcam is free. What it is built with is in [LICENSES.txt](https://github.com/rohzzn/pcdashcam/releases/latest/download/LICENSES.txt). The day in the picture is made up. Names and logos belong to their owners.
