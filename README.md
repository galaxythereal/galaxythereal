<h1 align="center">Mahmoud Ezzat</h1>

<p align="center">
  <b>AI engineer.</b> Computer vision and signal models, optimised until they run in real time on hardware that fits in a power budget —<br>
  pruning and quantisation, TensorRT on Jetson, and CNN inference down to the RTL.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/TensorRT-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="TensorRT">
  <img src="https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white" alt="ONNX">
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/Verilog-B2B7F8?style=flat-square&logo=verilog&logoColor=black" alt="Verilog">
</p>

---

### Focus

- **Edge inference** — pruning, quantisation and TensorRT/ONNX deployment on Jetson-class hardware.
- **Computer vision & signal models** — object tracking, EEG/BCI classification, sensor fusion.
- **AI on silicon** — CNN accelerators and systolic arrays in Verilog, taped out to SKY130 — where the model *is* the datapath.

### Selected work

| Project | What it does |
| --- | --- |
| **[UETrack — MTC-AIC4](https://github.com/galaxythereal/MTC-AIC4_STAGE_II)** &nbsp;<img src="https://img.shields.io/github/actions/workflow/status/galaxythereal/MTC-AIC4_STAGE_II/ci.yml?style=flat-square&label=CI" alt="CI"> | Efficient aerial single-object tracking. Pruned UETrack (FastiTPN-Tiny encoder, anchor-free CENTER head) to a vision-only core and shipped it as a TensorRT FP16 engine on a Jetson Orin Nano (4 GB), with automatic TensorRT → ONNX Runtime → PyTorch backend fallback. **~93 FPS sustained over 74,293 frames**, ≈5 ms/frame compute. |
| **[EEG Classification — MTC-AIC3](https://github.com/galaxythereal/FEEG)** | Brain–computer interface competition entry: two independent pipelines for SSVEP and Motor Imagery tasks, trained separately and merged into a single submission. |
| **VBT Accelerator — SKY130 ASIC** &nbsp;<img src="https://img.shields.io/badge/private-Apache%202.0-6e7681?style=flat-square" alt="private"> | A barbell-mounted, single-IMU edge-AI chip that turns raw motion into a lift verdict. Full on-chip pipeline: SPI front-end -> Gram-Schmidt orientation -> biquad filtering -> velocity integration -> per-rep features -> an **INT8 MLP (70&rarr;128&rarr;64&rarr;3)** classifier. One rate-agnostic RTL tree hardens as a **Caravel user macro on SKY130** *and* runs unchanged on FPGA through a fully open flow. **21/21 Icarus regression, bit-exact against a C golden model.** |
| **VBT Data Collection Platform** &nbsp;<img src="https://img.shields.io/badge/private-research%20in%20review-6e7681?style=flat-square" alt="private"> | Research-grade C++ capture platform for velocity-based training — IMU + camera fusion, BIDS-style dataset layout, per-file SHA-256 manifests, build provenance and crash-recoverable sessions. Paper under review (NILES 2026). |
| **[LeNet-5 CNN on FPGA](https://github.com/galaxythereal/IEEE_CASS_Digital_Design_Competition)** | MNIST classifier as pure hardware on an Arty A7 — systolic PE array, conv/maxpool/FC layers and a master FSM in Verilog. IEEE CASS 2025. |
| **[Optical Mark Recognition](https://github.com/galaxythereal/OMR-System)** | Bubble-sheet grading from photographs: classical image processing feeding an ML classifier for answer detection. |

Also: [IMU streaming on Arty A7](https://github.com/galaxythereal/arty_a7_icm42688-p) with a 13-state EKF and ZUPT (123/123 RTL tests passing), a [4×4 systolic array demo](https://github.com/galaxythereal/systolic_demo), and a [Linux kernel monitoring module](https://github.com/galaxythereal/Kernel_Monitor).

### Currently

Computer Engineering at Menoufia University. Working on real-time vision on embedded accelerators and sensor fusion for human-motion capture. Open to AI / ML engineering and edge-inference roles.

<sub>Full-stack web and React Native work — LMS platforms and mobile apps — is secondary, and mostly lives in private repositories.</sub>

<p align="left">
  <a href="https://galaxythereal.github.io">Website</a> ·
  <a href="https://linkedin.com/in/eng-mahmoud-ezzat">LinkedIn</a>
</p>
