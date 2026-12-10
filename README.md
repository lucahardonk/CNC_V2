# CNC V2: My First Self-Made CNC

A small 3-axis CNC that I designed and built with 3D-printed parts, an Arduino Uno running GRBL and stepper drivers, to learn how 3D printers and CNC machines really work.

![Type: Personal project](https://img.shields.io/badge/Type-Personal%20project-blue)
![Status: Finished](https://img.shields.io/badge/Status-Finished-brightgreen)
![Category: Embedded](https://img.shields.io/badge/Category-Embedded-purple)
![Arduino](https://img.shields.io/badge/Arduino-Uno-00979D?logo=arduino&logoColor=white)
![GRBL](https://img.shields.io/badge/Firmware-GRBL-lightgrey)
![3D printed](https://img.shields.io/badge/Parts-3D%20printed-orange)

![CNC V2 poster: the self-made 3-axis CNC with 3D-printed parts on a wooden base](project_poster.png)

▶️ Videos: [CNC V2 running (short clip)](media/cnc_v2_demo_1.mp4) · [CNC V2 running](media/cnc_v2_demo_2.mp4)

## 📚 Contents

- [Project Description](#project-description)
- [How it works](#operation)
- [Technology and engineering decisions](#technology)
- [Project structure](#structure)
- [Project photos](#photos)
- [Hardware and components](#hardware)
- [Authors and contributions](#authors)
- [Future work](#future)

<a id="project-description"></a>
## 🎯 Project Description

This was my **very first CNC**. Version 1 was not usable, but **V2 was reliable and precise**.

I started the project to **learn how 3D printers and CNC machines work**, and because I wanted to make **custom PCBs**. It was my **first year at university**, and I was attending a **linear algebra** course at the same time, so it was a perfect fit, even if nobody really looked at it.

Overall the project turned out well: the machine worked perfectly, but it was a bit **too small**. Later I discontinued it in favour of a bigger (but not really better) Chinese QueenBee Pro kit, which became my [CNC V3](https://github.com/lucahardonk/CNC_V3).

> The repository contains only the documentation: no design files or code were uploaded.

<a id="operation"></a>
## ⚙️ How It Works

1. **Design:** the part is modelled in CAD, first **SolidWorks** and later **Fusion 360**.
2. **CAM and post-processing:** the toolpaths are exported as **G-code**, post-processed for GRBL.
3. **Control:** the G-code is streamed to an **Arduino Uno running GRBL**, which turns each line into step and direction pulses.
4. **Motion:** one **stepper driver per motor** powers the steppers that move the three axes.

<a id="technology"></a>
## 🛠️ Technology and Engineering Decisions

| Technology or component | Role in this build | What I personally did |
| --- | --- | --- |
| 3D-printed parts | Carriages, motor mounts and brackets | Printed them on my 3D printer and assembled the frame |
| Stepper motors and drivers | Axis motion | Learned how they work, wired them to the Uno and set them up |
| Arduino Uno + GRBL | Motion controller | Studied the GRBL firmware and configured it |
| SolidWorks, then Fusion 360 | CAD and G-code export | Learned to export the toolpaths and post-process them for GRBL |

### 🔍 Engineering Spotlight: Belt drive vs screw drive

**Why it mattered:** **V1 was belt driven** and wasn't usable for cutting. Building it taught me, in practice, what **mechanical stiffness** and **play** mean.

**Implementation:** V2 was rebuilt with these lessons in mind and turned out reliable and precise. The project taught me a lot about stiffness, play, and belt-driven vs screw-driven axes.

<a id="structure"></a>
## 🔧 Project Structure

```
CAD (SolidWorks / Fusion 360) ──▶ G-code (post-processed for GRBL)
        │ USB
        ▼
Arduino Uno + GRBL ──step/dir (pins 2–7)──▶ stepper drivers ──▶ X, Y, Z stepper motors
```

<a id="photos"></a>
## 🖼️ Project Photos

![Wiring reference: Arduino Uno connected to four stepper drivers, pins 2 to 7 for step and direction](media/wiring_reference.jpg)

*The wiring reference I followed: step on pins 2–4 and direction on pins 5–7 of the Uno, one driver per motor (two for the Y axis).*

![The CNC being built on the workbench, next to the soldering station](media/build_on_bench.jpg)

*The build on the workbench: 3D-printed parts in yellow, blue and red, with the soldering station still out.*

![The finished CNC V2 with the spindle mounted](media/cnc_v2_finished.jpg)

*The finished machine with the spindle mounted.*

<a id="hardware"></a>
## 🧩 Hardware and Components

| Component | Quantity | Function |
| --- | ---: | --- |
| Arduino Uno with GRBL | 1 | Motion controller |
| Stepper driver | 4 | One per motor (X, two on Y, Z) |
| Stepper motor | 4 | Axis motion |
| 3D-printed parts | — | Carriages, mounts and brackets |
| Spindle | 1 | Cutting tool |

<a id="authors"></a>
## 👤 Authors and Contributions

- **Luca Hardonk** designed, printed, assembled, wired and configured the machine.

<a id="future"></a>
## 🔭 Future Work

- **What I'd do differently:** make it bigger. The machine worked perfectly but its working area was too small, which is why I moved to a larger machine (CNC V3).
