# Laser Speckle Contrast Imaging Platform — High-Level Overview

**Multi-Process Python Control, Acquisition & Calibration Platform (Overview Only)**  
*Developed during Junior Research Fellowship (Nov 2024 – Jan 2026) · IIT Bombay, Dept. of Biosciences & Bioengineering · PI: Prof. Hari M. Varma*

> [!IMPORTANT]
> **Confidentiality Notice:** This repository contains a **sanitized, high-level architectural overview only**. Proprietary source code, vendor SDK files, hardware register maps, internal configuration files, and operational manuals are **intentionally kept private**.  
> For a **runnable, hardware-free Python implementation** with automated V&V verification, please see [`lsci-simulation-workbench`](https://github.com/arghyamondal13glitch/lsci-simulation-workbench).

---

## Project Summary

A modular, multi-process Python desktop platform designed to integrate scientific camera acquisition, real-time Laser Speckle Contrast Imaging (LSCI), two-axis beam steering, motorized stage control, laser current monitoring, electrical stimulation synchronization, and structured session logging for small-animal cerebral blood flow studies.

- **Role:** Junior Research Fellow (JRF) — software architecture, hardware integration, calibration workflows, intensity profiling, data logging, and technical user documentation.
- **Supervision:** Prof. Hari M. Varma, Dept. of Biosciences & Bioengineering, IIT Bombay.

---

## Core Imaging Concept

When coherent laser light illuminates tissue, scattering fluctuations reduce local speckle contrast $K$:

$$K = \frac{\sigma}{\langle I \rangle}$$

- **Frame-stack speckle contrast capture:** computes temporal contrast across $N$-frame stacks for quantitative 12-bit/16-bit offline analysis.
- **Real-time speckle contrast preview:** computes rolling inverse-square scaling ($1 / K^2$) with interactive C-axis display scaling and a `viridis` colorbar.

---

## Key Capabilities Implemented

- **Process-Isolated Camera Acquisition:** Separate worker process communicating over multiprocessing queues to keep the desktop UI responsive during preview and capture.
- **Dual-Panel Visualization:** Live raw preview alongside false-color speckle contrast display, dynamic ROI cropping, adjustable contrast sliders, and dynamic `px/mm` ruler scaling.
- **Beam-Steering Calibration & Grid Scanning:** Supports manual, dial-based, hybrid, and click-assisted calibration grids (`2×2`, `2×3`, `3×2`, `3×3`) using `scikit-learn` `LinearRegression` to map image coordinates to mirror angles, with JSON/binary backup and restore.
- **Multi-Device Instrumentation Integration:** Auto-detected serial connections using `pymodbus` and `pyserial` for peripheral relay power control, beam steering, camera focus axis, XYZ stereotaxic positioning (*Fast*, *Slow*, *SV Precise* modes), and real-time laser current monitoring.
- **Synchronized Stimulation & Multi-Capture:** Automated multi-exposure sweeps classified by session type (*Dark*, *Baseline*, *Stimulation*) with optional `PyDAQmx` digital-pulse stimulation triggers, pause/resume/abort controls, and timing efficiency reports.
- **Intensity Profiling & Structured Export:** Dual-mode line-profile analysis (live & speckle contrast) exporting 16-bit PNG, 8-bit preview PNG, MATLAB-compatible `.mat` files, and formatted `.docx` metadata/timing reports.

---

## High-Level Architecture

```mermaid
flowchart LR
    GUI["Main Process<br/>Desktop UI & Coordinator"]
    Q["Multiprocessing Queues<br/>(Commands / Frames)"]
    CAM["Worker Process<br/>Scientific Camera Loop"]
    CAL["Calibration & ROI Mapper<br/>(Linear Regression)"]
    HW["External Lab Hardware<br/>(MODBUS Serial, Serial, DAQ)"]
    OUT["Structured Exports<br/>(PNG, MAT, JSON, DOCX)"]

    GUI <--> Q <--> CAM
    GUI --> CAL --> HW
    GUI --> HW
    GUI --> OUT
```

---

## Technology Stack

- **Desktop UI & Plotting:** `Tkinter`, `CustomTkinter`, `tkdial`, `Matplotlib`, `Pillow`
- **Scientific & Imaging:** `NumPy`, `SciPy`, `OpenCV`, `scikit-learn` (`LinearRegression` for galvo calibration)
- **Instrumentation & I/O:** `scTDC` *(vendor SDK, private)*, `PyDAQmx`, `pymodbus`, `pyserial`, `python-docx`, `pygame`
- **Concurrency:** Python `multiprocessing`, `threading`, `queue`

---

## Notice & Contact

This high-level overview is shared for portfolio reference only. Redistribution or reuse of underlying laboratory software requires explicit permission from the Principal Investigator at IIT Bombay.

- **Developer:** Arghya Mondal — [arghyamondal13@gmail.com](mailto:arghyamondal13@gmail.com) · [LinkedIn](https://www.linkedin.com/in/arghyamonelecengg)
- **Principal Investigator:** Prof. Hari M. Varma, Dept. of Biosciences & Bioengineering, IIT Bombay
