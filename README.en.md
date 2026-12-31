<p align="center">
  <a href="https://caseforge.cn/en/"><img src="images/icon.png" width="96" alt="CaseForge"></a>
</p>

<h1 align="center">CaseForge</h1>

<p align="center"><b>Open a PCB model, get its case</b></p>

<p align="center">
  <a href="https://github.com/huyidao625/CaseForge/releases/latest"><img src="https://img.shields.io/github/v/release/huyidao625/CaseForge" alt="Release"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078d4" alt="Windows 10 / 11">
  <img src="https://img.shields.io/badge/macOS-Apple%20silicon-555555" alt="macOS (Apple silicon)">
  <img src="https://img.shields.io/badge/Linux-x86--64-f0a500" alt="Linux x86-64">
  <a href="https://caseforge.cn/app/"><img src="https://img.shields.io/badge/online-open%20and%20use-0f766e" alt="Online version"></a>
  <a href="https://jlc-ext.com/item/hfdf/caseforge"><img src="https://img.shields.io/badge/EasyEDA%20Pro-extension-e2541b" alt="EasyEDA Pro extension"></a>
  <img src="https://img.shields.io/badge/price-free-2e7d32" alt="Free">
  <a href="https://caseforge.cn/en/"><img src="https://img.shields.io/badge/website-caseforge.cn-1e88e5" alt="Website"></a>
</p>

<p align="center">
  <a href="https://caseforge.cn/app/"><b>🌐 Open the online version</b></a> ·
  <a href="https://jlc-ext.com/item/hfdf/caseforge"><b>🧩 EasyEDA Pro extension</b></a> ·
  <a href="https://github.com/huyidao625/CaseForge/releases/latest"><b>🖥️ Download the desktop program</b></a>
</p>

<p align="center">
  <a href="README.md">中文</a> | English
</p>

CaseForge is free. It reads a PCB's STEP model, finds the board, its mounting holes and connectors, and makes a **two-part case**, snapped or screwed together, ready to 3D print. Every size is a parameter, every step can be rolled back, and it exports STL, 3MF and STEP. No CAD skills needed, nothing drawn from scratch.

Use it in the **browser**, inside **EasyEDA Pro**, or as a **desktop program** for Windows, macOS and Linux.

✅ **Free, every feature** · no ads, no sign-up · no pop-ups, no backdoors

It works with the STEP PCB models EasyEDA exports, and those of KiCad, Altium, Allegro / OrCAD, PADS, EAGLE and others.

![CaseForge main window](images/main-1200.webp)

## Three editions

| Edition | For | Where |
|---|---|---|
| 🌐 **Online** (in Chinese) | Trying it out, or a one-off case. Nothing to install: open a STEP in a computer's browser | [caseforge.cn/app](https://caseforge.cn/app/) · [Guide](https://caseforge.cn/en/docs/online/) |
| 🧩 **Extension** (in Chinese) | Boards drawn in EasyEDA Pro (3.2 or later). No STEP export: one menu click makes the case | [Extension store](https://jlc-ext.com/item/hfdf/caseforge) · [Guide](https://caseforge.cn/en/docs/eda/) |
| 🖥️ **Desktop** | Regular use, or large boards. Every feature, and faster | [Download](#download-the-desktop-program) · [Guide](https://caseforge.cn/en/docs/) |

| Online | EasyEDA Pro extension |
|---|---|
| ![Online version](images/online-800.webp) | ![EasyEDA Pro extension](images/eda-800.webp) |

All three run the same core: they find the connectors, cut the openings, let you change the parameters, and export STL, 3MF and STEP. Screens, saved projects, editing opening packs and showcase pictures are in the desktop program only.

🔒 **Your board is not uploaded**: the online version and the extension compute on your own computer too.

## Download the desktop program

| Where | What |
|---|---|
| [**GitHub Releases**](https://github.com/huyidao625/CaseForge/releases/latest) | Packages for Windows, macOS and Linux, with release notes |
| [**Website**](https://caseforge.cn/en/download/) | Also a Baidu Netdisk link, faster in mainland China |

Requires Windows 10 (1809 or later) / 11; macOS on Apple silicon; or Linux on x86-64 (Ubuntu 22.04, Debian 12, Fedora 35, RHEL 9 or later). [Which download](https://caseforge.cn/en/docs/install/) helps you choose.

## A case in three steps

1. **Import the STEP**: export the PCB's 3D model with its parts from EasyEDA (or KiCad, Altium and others) and drop it on the window. The extension does not need this.
2. **Detection**: the outline, thickness, mounting holes and connectors such as USB and pin headers are found, and each opening's face is chosen.
3. **Adjust and export**: tune parameters step by step on the timeline, check sizes and interferences, then export for your slicer.

## Features

As in the desktop program.

- **Connector detection**: opening packs with over 40,000 models tell what a part is; one not in them is judged by its designator, footprint and shape (USB, RJ45, HDMI, TF card, FPC and more). A part recognized wrong can go into "My pack".
- **Straight and right-angle headers**: a straight header opens the top (or the bottom), a right-angle one the side it points to, the whole plastic body.
- **Mounting holes and standoffs**: M3 holes found, standoffs, locating pins and press posts grown; a board without holes sits on a ledge under a rib.
- **Two-part case with lip and snaps**: the shells line up on a lip and snap together; wall, gaps and split height are all adjustable.
- **Screw-fastened case**: screws through the mounting holes hold the shells together; M2 to M4 chosen for you, self-tapping, heat-set insert or hex nut.
- **Openings and plug recesses**: openings follow the connector's shape, each with its own tolerance, extra room and recess.
- **Tactile buttons**: a flexure key in the top lid presses the button; where a flexure does not fit, a key post printed apart.
- **Vents and texture**: slots, round or hex holes clear of the connectors; a shallow texture on top and bottom against warping and layer lines.
- **Timeline and rollback**: each step is computed and cached on its own; a change recomputes only what follows, and a double-click goes back to any step.
- **Dimensions, sections, exploded view**: overall size and walls at a click; cut anywhere to look inside; pull the shells and parts apart to see every layer.
- **Interference check**: finds where the case touches a part or comes too close, and a double-click jumps to the step and parameter behind it.
- **Showcase pictures**: an exploded view (PNG) or an animation (GIF), turning or growing layer by layer.
- **Chinese and English**: one click on the toolbar switches.

| Openings | Exploded view | Interference check |
|---|---|---|
| ![Openings](images/cutouts-800.webp) | ![Exploded view](images/explode-800.webp) | ![Interference check](images/check-800.webp) |

## Documentation

- [Features](https://caseforge.cn/en/features/)
- [User guide](https://caseforge.cn/en/docs/)
- [Tested boards](https://caseforge.cn/en/compat/): real PCBs run from start to end, and the connectors recognized
- [FAQ](https://caseforge.cn/en/faq/)
- [Changelog](https://caseforge.cn/en/changelog/)

## Feedback

Problems, ideas, a board CaseForge gets wrong: open an [issue](https://github.com/huyidao625/CaseForge/issues), saying which edition you use, ideally with the STEP file and a screenshot.

If CaseForge helps you, a ⭐ Star helps other hardware makers find it.

## License

[MIT](LICENSE)
