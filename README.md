<h1 align="center">Mahmoud Ezzat</h1>

<p align="center">
  <b>AI &amp; digital design.</b> I build the hardware that machine learning runs on —<br>
  CNN accelerators in Verilog, edge inference on Jetson, and FPGA systems on a fully open-source toolchain.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Verilog-B2B7F8?style=flat-square&logo=verilog&logoColor=black" alt="Verilog">
  <img src="https://img.shields.io/badge/SystemVerilog-1D4F91?style=flat-square" alt="SystemVerilog">
  <img src="https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white" alt="C">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/TensorRT-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="TensorRT">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
</p>

---

### Focus

- **AI acceleration on hardware** — CNN inference in RTL, systolic arrays, quantised edge deployment.
- **Digital design & FPGA** — Verilog on Arty/Nexys A7, driven end-to-end by open tooling (Yosys → nextpnr-xilinx → prjxray → openFPGALoader).
- **Embedded systems** — Linux kernel modules, bare-metal AVR, SPI/UART sensor pipelines and sensor fusion.

### Selected work

| Project | What it does |
| --- | --- |
| **[LeNet-5 CNN on FPGA](https://github.com/galaxythereal/IEEE_CASS_Digital_Design_Competition)** | MNIST classifier accelerated on an Arty A7 — systolic PE array, conv/maxpool/FC layers and a master FSM, all in Verilog. Built for IEEE CASS 2025. |
| **[UETrack — MTC-AIC4](https://github.com/galaxythereal/MTC-AIC4_STAGE_II)** &nbsp;<img src="https://img.shields.io/github/actions/workflow/status/galaxythereal/MTC-AIC4_STAGE_II/ci.yml?style=flat-square&label=CI" alt="CI"> | Aerial single-object tracker pruned to a vision-only core and deployed as a TensorRT FP16 engine on a Jetson Orin Nano (4 GB). **~93 FPS sustained across 74,293 frames**, ≈5 ms/frame compute. |
| **[Systolic Array on Artix-7](https://github.com/galaxythereal/systolic_demo)** | A 4×4 fixed-weight systolic array that makes dataflow visible on the board's LEDs — the primitive behind every CNN accelerator, made legible. |
| **[ICM-42688-P IMU on Arty A7](https://github.com/galaxythereal/arty_a7_icm42688-p)** | End-to-end FPGA sensor pipeline: SPI Mode 0 burst polling, ~1 kHz UART streaming, and a host-side 13-state EKF with ZUPT. **123/123 RTL + 19/19 estimator tests passing.** |
| **[EEG Classification — MTC-AIC3](https://github.com/galaxythereal/FEEG)** | Brain–computer interface pipelines for SSVEP and Motor Imagery tasks, merged into a single competition submission. |

Also: [Linux kernel monitoring module](https://github.com/galaxythereal/Kernel_Monitor) (C), and [optical mark recognition](https://github.com/galaxythereal/OMR-System) with OpenCV.

### Currently

Computer Engineering at Menoufia University. Working on FPGA-accelerated inference and sensor fusion, and open to embedded, digital-design and edge-AI roles.

<sub>Full-stack web and React Native work — LMS platforms and mobile apps — is secondary to the above, and mostly lives in private repositories.</sub>

<p align="left">
  <a href="https://galaxythereal.github.io">Website</a> ·
  <a href="https://linkedin.com/in/eng-mahmoud-ezzat">LinkedIn</a>
</p>
