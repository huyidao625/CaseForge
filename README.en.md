<p align="center">
  <a href="https://caseforge.cn/en/"><img src="https://caseforge.cn/apple-touch-icon.png" width="96" alt="CaseForge"></a>
</p>

<h1 align="center">CaseForge</h1>

<p align="center"><b>Open a PCB model, get its case</b></p>

<p align="center">
  <a href="https://github.com/huyidao625/CaseForge/releases/latest"><img src="https://img.shields.io/github/v/release/huyidao625/CaseForge" alt="Release"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078d4" alt="Windows 10 / 11">
  <img src="https://img.shields.io/badge/price-free-2e7d32" alt="Free">
  <a href="https://caseforge.cn/en/"><img src="https://img.shields.io/badge/website-caseforge.cn-1e88e5" alt="Website"></a>
</p>

<p align="center">
  <a href="README.md">中文</a> | English
</p>

CaseForge is a free Windows program. It reads a PCB's STEP model, finds the board, its mounting holes and connectors, and makes a **two-part snap-fit case** ready to 3D print. Every size is a parameter, every step can be rolled back, and it exports STL, 3MF and STEP. No CAD skills needed, nothing drawn from scratch.

It works with the STEP PCB models EasyEDA exports, and those of KiCad, Altium, Allegro / OrCAD, PADS, EAGLE and others.

![CaseForge main window](https://caseforge.cn/images/screens/main-1200.webp)

## Download

| Where | What |
|---|---|
| [**GitHub Releases**](https://github.com/huyidao625/CaseForge/releases/latest) | The installer (`setup.exe`) and a portable zip, with release notes |
| [**Website**](https://caseforge.cn/en/download/) | Also a Baidu Netdisk link, faster in mainland China |

Requires Windows 10 / 11, 64-bit.

## A case in three steps

1. **Import the STEP**: export the PCB's 3D model with its parts from EasyEDA (or KiCad, Altium and others) and drop it on the window.
2. **Detection**: the outline, thickness, mounting holes and connectors such as USB and pin headers are found, and each opening's face is chosen.
3. **Adjust and export**: tune parameters step by step on the timeline, check sizes and interferences, then export for your slicer.

## Features

- **Connector detection**: a built-in catalog (USB-A/B/C, Micro USB, RJ45, HDMI, TF card, FPC and more) tells each part's kind and face from its designator, footprint and shape.
- **Straight and right-angle headers**: a straight header opens the top (or the bottom), a right-angle one the side it points to, the whole plastic body.
- **Mounting holes and standoffs**: M3 holes found, standoffs, locating pins and press posts grown; a board without holes sits on a ledge under a rib.
- **Two-part case with lip and snaps**: the shells line up on a lip and snap together; wall, gaps and split height are all adjustable.
- **Openings and plug recesses**: openings follow the connector's shape, each with its own tolerance, extra room and recess.
- **Tactile buttons**: a flexure key in the top lid presses the button; where a flexure does not fit, a key post printed apart.
- **Vents and texture**: slots, round or hex holes clear of the connectors; a shallow texture on top and bottom against warping and layer lines.
- **Timeline and rollback**: each step is computed and cached on its own; a change recomputes only what follows, and a double-click goes back to any step.
- **Dimensions, sections, exploded view**: overall size and walls at a click; cut anywhere to look inside; pull the shells and parts apart to see every layer.
- **Interference check**: finds where the case touches a part or comes too close, and a double-click jumps to the step and parameter behind it.
- **Chinese and English**: one click on the toolbar switches.

| Openings | Exploded view | Interference check |
|---|---|---|
| ![Openings](https://caseforge.cn/images/screens/cutouts-800.webp) | ![Exploded view](https://caseforge.cn/images/screens/explode-800.webp) | ![Interference check](https://caseforge.cn/images/screens/check-800.webp) |

## Documentation

- [Features](https://caseforge.cn/en/features/)
- [User guide](https://caseforge.cn/en/docs/)
- [Tested boards](https://caseforge.cn/en/compat/): real PCBs run from start to end, and the connectors recognized
- [FAQ](https://caseforge.cn/en/faq/)
- [Changelog](https://caseforge.cn/en/changelog/)

## Feedback

Problems, ideas, a board CaseForge gets wrong: open an [issue](https://github.com/huyidao625/CaseForge/issues), ideally with the STEP file and a screenshot.

If CaseForge helps you, a ⭐ Star helps other hardware makers find it.

## License

[MIT](LICENSE)
