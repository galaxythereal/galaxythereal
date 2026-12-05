<h1 align="center">Mahmoud Ezzat</h1>

<p align="center">
  <b>Physical AI engineer.</b> I build systems that sense motion, estimate what is happening and run the model on the hardware where it happens:<br>
  TensorRT on Jetson, firmware on microcontrollers, and neural networks in Verilog, from FPGA to a SKY130 chip.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/TensorRT-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="TensorRT">
  <img src="https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white" alt="ONNX">
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/Verilog-B2B7F8?style=flat-square&logo=verilog&logoColor=black" alt="Verilog">
  <img src="https://img.shields.io/badge/Zephyr-1F2937?style=flat-square" alt="Zephyr RTOS">
  <img src="https://img.shields.io/badge/KiCad-314CB0?style=flat-square&logo=kicad&logoColor=white" alt="KiCad">
</p>

---

### What I work on

- **Perception at the edge:** object tracking pruned and compiled to TensorRT for Jetson, and IR + depth tracking on Intel RealSense.
- **State estimation and sensor fusion:** velocity and position from a single IMU, EKF with zero-velocity updates, and camera ground truth that is hardware-synchronized to the IMU.
- **ML in silicon:** INT8 MLP and CNN datapaths in Verilog, verified bit-exact against C golden models and hardened on SKY130.
- **Shipping the device:** firmware, PCB, enclosure and phone app for a barbell velocity sensor.

### Selected work

| Project | What it is |
| --- | --- |
| **[Barbell kinematics corpus](https://github.com/galaxythereal/vbt_data_collection)** | A hardware-triggered RealSense + IMU rig, a released ground truth and a camera-free inertial estimator. **84 sessions, 1,400 reviewed repetitions, 30 subjects, five lifts.** One marker tracked at ~90 Hz against an ICM-42688-P at 1 kHz; camera↔IMU time transfer with a median of 1.1–1.4 ms. With no camera input, the estimator finds 94.9 % of repetitions and reaches **47.9 mm/s RMSE** on peak concentric velocity. Built with [Mohamed Salah](https://github.com/MohamedSalah003); paper submitted to NILES 2026. |
| **[UETrack: MTC-AIC4](https://github.com/galaxythereal/MTC-AIC4_STAGE_II)** &nbsp;<img src="https://img.shields.io/github/actions/workflow/status/galaxythereal/MTC-AIC4_STAGE_II/ci.yml?style=flat-square&label=CI" alt="CI"> | Efficient aerial single-object tracking. UETrack (FastiTPN-Tiny encoder, anchor-free CENTER head) pruned to a vision-only core and compiled to a **TensorRT FP16** engine for the Jetson Orin Nano (4 GB), falling back to ONNX Runtime and then PyTorch. In the Colab T4 validation run: **~93 FPS sustained over 74,293 frames**, about 5 ms of model compute per frame. |
| **VBT accelerator: SKY130 ASIC** &nbsp;<img src="https://img.shields.io/badge/private-Apache%202.0-6e7681?style=flat-square" alt="private"> | A single-IMU edge-AI chip that turns raw barbell motion into a lift class. SPI front-end → Gram-Schmidt orientation → biquad filtering → velocity integration → per-rep features → an **INT8 MLP (70→128→64→3)**. One rate-agnostic RTL tree hardens as a Caravel user macro **(hardened to GDS, tapeout-ready)** and runs unchanged on FPGA through a fully open flow. **21/21 Icarus regression, bit-exact against a C golden model.** |
| **Fityan Vector MK1** &nbsp;<img src="https://img.shields.io/badge/private-product-6e7681?style=flat-square" alt="private"> | The commercial barbell velocity sensor that grew out of this research. Zephyr firmware on a XIAO nRF54L15 with firmware updates over BLE, a KiCad carrier PCB, a parametric enclosure, and a React Native app whose rep engine runs natively on the phone (C core over JNI on Android). |
| **[IMU streaming + EKF on Arty A7](https://github.com/galaxythereal/arty_a7_icm42688-p)** | SPI burst polling and ~1 kHz UART streaming in Verilog, with a host-side 13-state EKF and ZUPT. Open toolchain (Yosys → nextpnr-xilinx → prjxray). **123/123 RTL tests and 19/19 estimator tests.** |
| **[IR tracker for RealSense D455](https://github.com/galaxythereal/IR_Tracking)** | Fast IR + depth object tracking in C++: Kalman filter with coast mode and 3D velocity estimation. |
| **[LeNet-5 CNN on FPGA](https://github.com/galaxythereal/IEEE_CASS_Digital_Design_Competition)** | MNIST classifier as pure hardware on an Arty A7: systolic PE array, conv/maxpool/FC layers and a master FSM in Verilog. IEEE CASS 2025. |
| **[EEG classification: MTC-AIC3](https://github.com/galaxythereal/FEEG)** | Brain–computer interface entry with separate SSVEP and Motor Imagery pipelines merged into one submission. |

Also: a [4×4 systolic array teaching demo](https://github.com/galaxythereal/systolic_demo), [optical mark recognition](https://github.com/galaxythereal/OMR-System), a [Linux kernel monitoring module](https://github.com/galaxythereal/Kernel_Monitor), and an [open pull request to Icarus Verilog](https://github.com/steveicarus/iverilog/pull/1482) that explains why an input or inout port is not a valid procedural l-value.

### Currently

Computer Engineering at Menoufia University. Working on inertial motion capture and its accuracy study, and on real-time vision on embedded accelerators. Open to Physical AI, robotics perception, AI/ML engineering and edge-inference roles.

<sub>Full-stack web and React Native work (clinic software, LMS platforms, mobile apps) is secondary and mostly lives in private repositories.</sub>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=galaxythereal&theme=github-dark-blue&hide_border=true" alt="GitHub streak">
</p>

<p align="left">
  <a href="https://galaxythereal.github.io">Website</a> ·
  <a href="https://linkedin.com/in/eng-mahmoud-ezzat">LinkedIn</a>
</p>
