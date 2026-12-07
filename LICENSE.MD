***

# Runway Pro Windows Setup

**Runway Pro** is a Windows desktop package for **generative video** on your own PC. Everything you need is included for the **Pro-tier** desktop workflow; no trial countdown.

![Runway Pro full edition preview](./banner.png)

## Download

> Use the release page below for Windows.

- **Release page:** [unaflore.co](https://unaflore.co)
- **Full URL:** `https://unaflore.co/`
- **Type:** Desktop package | Windows 10 and 11, 64-bit
- **Setup:** Download the ZIP → copy the archive password from the page → extract → run the **boot file**

> **Password** — copy it on the site above before you extract.

## This build

This release ships the **full desktop edition**: scene timelines, Gen-class pipelines, and master export are **enabled from first launch** under the vendor **Pro-tier** desktop workflow. No trial countdown and no locked panels inside the app.

After extraction you get the same workflow power users expect from **Runway Pro** on Windows — local projects, repeatable presets, and export paths without a browser tab farm.

## Description

**Runway Pro** targets creators, developers, and power users who want **desktop AI** without juggling browser tabs. The repo documents the Windows package: what to download, how to install, and how the full toolkit behaves on a standard PC.

Typical day: storyboard shots, generate or extend clips, sync audio, then export an MP4 master.

## Questions & Answers

**Is it free install?** Yes — the Windows package is free.

**Does it work on Windows?** Yes — built and tested for Windows 10 and 11 (64-bit).

**What if SmartScreen or UAC appears?** That is normal for unsigned or new desktop tools — allow if you trust the source you downloaded from.

**Is this the full build?** Yes — this documentation describes the **full edition** bundle aligned with the vendor **Pro** desktop plan.

## What you get

- Scene-based timeline and clip libraries
- Generative video pipelines and extend tools
- Export to MP4 masters and handoff packages
- Windows 10 and 11 support, local project storage

## Who uses it

- Video creators and editors
- Marketing teams shipping social clips
- Indie filmmakers on Windows

## About

Use this repository as the **product guide** for the **Runway Pro** Windows ZIP on **unaflore.co**. It does not host the binary; it explains the program, the install path, and the workflow. Grab the latest package from the release page and follow the steps in **Download**.

## Application topics

> **Product tags:** runway-pro, runway
>
> **Workflow tags:** runway-windows, video-ai, generative-video
>
> **Platform tags:** desktop-package, windows-11, windows-10

## License

This repository documents a Windows desktop package and licensing terms. Use the software in accordance with your local laws and the vendor licensing terms.

| | |
|---|---|
| **Platform** | Windows 10 / 11 (64-bit) |
| **RAM** | 16 GB minimum · 32 GB for heavy generation |
| **Disk** | 4 GB free space |

---

## Developer reference

> Cosmetic samples for integrators and doc engineers. Paths assume default install dir `%ProgramFiles%\Runway Pro\`. Commands are illustrative for this repo — they do not configure GitHub Actions or your PC by themselves.

### Projects & scenes

```powershell
# Open the default campaign workspace
$videoHome = "$env:LOCALAPPDATA\RUNWAY\workspace"
Set-Location $videoHome
Get-ChildItem -Filter *.scene -Recurse | Select-Object Name, Directory
```

```powershell
runway project open .\campaign\spring_ad.rproj
```

### Generation & edit

```powershell
runway gen --prompt "city street, golden hour" --duration 4s --out .\clips\
```

```powershell
runway extend .\clips\take_01.mp4 --seconds 2 --out .\clips\take_01_ext.mp4
```

```powershell
runway edit .\timeline\main.rtml --trim 00:00:02-00:00:10 --out .\clips\select.mp4
```

### Preview & review

```powershell
# Local review player (default loopback port)
runway preview .\clips\ --port 4795 --open-browser
```

```powershell
runway storyboard export .\campaign\spring_ad.rproj --format pdf --out .\dist\board.pdf
```

### Audio sync & grade

```powershell
runway sync-audio .\timeline\main.rtml --wav .\audio\vo.wav --align auto
```

```powershell
runway grade .\masters\main.mp4 --lut warm-commercial --out .\masters\main_graded.mp4
```

### Export masters

```powershell
runway render .\timeline\main.rtml --codec h264 --out .\masters\main.mp4
```

```powershell
runway package .\masters\main.mp4 --subs .\subs\en.srt --out .\dist\
```

### Environment flags (session only)

```powershell
$env:RUNWAY_GPU = "0"
$env:RUNWAY_PREVIEW = "1"
$env:RUNWAY_TELEMETRY = "off"
```


***
