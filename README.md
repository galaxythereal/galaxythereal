<h1 align="center">Mahmoud Ezzat</h1>

<p align="center">
  Computer Engineering student at Menoufia University.<br>
  I build systems that run close to the metal — RTL on FPGAs, kernel modules, and ML that has to fit in a power budget.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Verilog-B2B7F8?style=flat-square&logo=verilog&logoColor=black" alt="Verilog">
  <img src="https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white" alt="C">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/Yosys%20%2F%20nextpnr-3776AB?style=flat-square" alt="Open FPGA toolchain">
</p>

---

### What I work on

- **FPGA & digital design** — Verilog RTL on Arty/Nexys A7, driven by a fully open-source flow (Yosys → nextpnr-xilinx → prjxray → openFPGALoader).
- **Embedded systems** — bare-metal AVR, Linux kernel modules, SPI/UART sensor pipelines.
- **ML on constrained hardware** — CNN accelerators in RTL, TensorRT deployment on Jetson.

### Selected work

| Project | What it does |
| --- | --- |
| **[ICM-42688-P IMU on Arty A7](https://github.com/galaxythereal/arty_a7_icm42688-p)** | End-to-end FPGA IMU pipeline: SPI Mode 0 burst polling, UART packet streaming at ~1 kHz, plus a host-side 13-state EKF with ZUPT for drift-free velocity tracking. **123/123 RTL + 19/19 estimator tests passing.** |
| **[LeNet-5 CNN on FPGA](https://github.com/galaxythereal/IEEE_CASS_Digital_Design_Competition)** | MNIST classifier accelerated on an Arty A7 — systolic PE array, conv/maxpool/FC layers and a master FSM, all in Verilog. Built for IEEE CASS 2025. |
| **[UETrack — MTC-AIC4](https://github.com/galaxythereal/MTC-AIC4_STAGE_II)** | Aerial single-object tracker pruned to a vision-only core and deployed as a TensorRT FP16 engine on a Jetson Orin Nano (4 GB). **~93 FPS sustained across 74,293 frames**, ≈5 ms/frame compute. |
| **[Systolic Array Demo](https://github.com/galaxythereal/systolic_demo)** | A 4×4 fixed-weight systolic array on Artix-7 that makes dataflow visible on the board's LEDs — built to teach how PEs actually propagate data. |
| **[Linux Kernel Monitor](https://github.com/galaxythereal/Kernel_Monitor)** | Kernel module plus userspace client exposing live CPU, memory and task internals. |

### Currently

Working on FPGA-accelerated inference and sensor fusion, and looking for embedded / digital-design opportunities.

<p align="left">
  <a href="https://galaxythereal.github.io">Website</a> ·
  <a href="https://linkedin.com/in/eng-mahmoud-ezzat">LinkedIn</a>
</p>

---

<img src="https://github-readme-stats.vercel.app/api?username=galaxythereal&show_icons=true&hide_border=true&theme=tokyonight&include_all_commits=true&count_private=true" alt="GitHub stats" height="150">
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=galaxythereal&layout=compact&hide_border=true&theme=tokyonight&langs_count=6" alt="Top languages" height="150">
