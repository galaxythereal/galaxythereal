<h1 align="center">Mahmoud Ezzat</h1>

<p align="center">
  <b>Physical AI engineer.</b> I build perception and motion-estimation systems and take them to the hardware they run on:<br>
  TensorRT on Jetson, firmware on microcontrollers, and RTL for FPGAs and a SkyWater 130 nm chip.
</p>

<p align="center">
  <b>Winner, 1st Place</b>, MTC-AIC4 (4th International AI Competition) &nbsp;·&nbsp; <b>First author</b>, IEEE NILES 2026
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

- **Perception at the edge:** object tracking pruned and compiled with TensorRT for Jetson, and IR + depth tracking on Intel RealSense.
- **State estimation and sensor fusion:** velocity from a single IMU, EKF with zero-velocity updates, and camera ground truth hardware-synchronized to the IMU.
- **ML in silicon:** an INT8 model with a bit-exact fixed-point golden model for a SkyWater 130 nm chip, and CNN inference in Verilog on FPGA.
- **Shipping the device:** firmware, PCB, enclosure and phone app for a barbell velocity sensor.

### Selected work

| Project | What it is |
| --- | --- |
| **[Efficient aerial object tracking](https://github.com/galaxythereal/MTC-AIC4_STAGE_II)** &nbsp;<img src="https://img.shields.io/github/actions/workflow/status/galaxythereal/MTC-AIC4_STAGE_II/ci.yml?style=flat-square&label=CI" alt="CI"> | **Winner, 1st Place** at MTC-AIC4 with Marina Mohsen (team SecondPass). Three trackers compared on accuracy and deployability; UETrack fine-tuned on 543 aerial sequences, pruned to a 26.62 M-parameter vision-only core, Conv–BN fused and compiled with TensorRT: **2.08× faster** at 4.66 ms/frame on a Tesla T4, with +0.007 AUC. |
| **Paper: [IEEE NILES 2026](https://github.com/galaxythereal/MTC-AIC4_STAGE_II)** | *Per-Frame Equivalence Is Not Closed-Loop Equivalence: Auditing the Embedded Deployment of an Aerial Object Tracker* (first author, with M. Mohsen). An optimization that is exact in algebra passed every per-frame check and still **lost 2.81 AUC points in closed loop**; paired cluster bootstraps resolve differences of 0.02 AUC. Presented October 2026; to be published in IEEE Xplore. |
| **Edge-AI inertial motion estimation** &nbsp;<img src="https://img.shields.io/badge/ChipFoundry-sponsored-6e7681?style=flat-square" alt="sponsored"> | Graduation research, technical lead. A RealSense D455 triggers an ICM-42688-P at 1 kHz: **0.92 ms** median alignment over 102,807 frame pairs; 84 sessions from 42 participants. An INT8 MLP correcting a physics model cuts peak-velocity RMSE from about 103 to **77.8 mm/s** (leave-one-session-out). Error analysis: repetition detection, not drift, dominates. Fixed-point C golden model, spec and test vectors for the SkyWater 130 nm chip's RTL; tape-out in progress. [Acquisition system and corpus](https://github.com/galaxythereal/vbt_data_collection). |
| **Fityan Vector MK1** &nbsp;<img src="https://img.shields.io/badge/private-product-6e7681?style=flat-square" alt="private"> | The barbell velocity sensor that grew out of the research ([fityan.lumenlabs.me](https://fityan.lumenlabs.me)): Zephyr firmware on a XIAO nRF54L15 with firmware updates over Bluetooth, a KiCad carrier board, a parametric enclosure, and a React Native app whose rep engine runs natively on the phone. |
| **[EEG brain–computer interface](https://github.com/galaxythereal/FEEG)** | MTC-AIC3, **5th of 215 teams**. Attention-augmented FEEGNet for 8-channel EEG, benchmarked against CCA, TRCA and Riemannian features: **93% SSVEP accuracy** (cross-validated), real-time factor 0.28. |
| **[IMU streaming + EKF on Arty A7](https://github.com/galaxythereal/arty_a7_icm42688-p)** &nbsp;<img src="https://img.shields.io/github/actions/workflow/status/galaxythereal/arty_a7_icm42688-p/ci.yml?style=flat-square&label=CI" alt="CI"> | SPI and UART cores in Verilog verified by **123/123 RTL tests**, feeding a host-side 13-state EKF with zero-velocity updates. Open toolchain (Yosys → nextpnr-xilinx → prjxray). |
| **[LeNet-5 CNN on FPGA](https://github.com/galaxythereal/IEEE_CASS_Digital_Design_Competition)** &nbsp;<img src="https://img.shields.io/github/actions/workflow/status/galaxythereal/IEEE_CASS_Digital_Design_Competition/ci.yml?style=flat-square&label=CI" alt="CI"> | Every layer in Verilog on an Artix-7: 8-bit fixed point (Q4.4), 24-bit DSP accumulators, ping-pong buffers and an FSM controller. IEEE CASS 2025. |
| **[IR tracker for RealSense D455](https://github.com/galaxythereal/IR_Tracking)** | Fast IR + depth object tracking in C++: Kalman filter with coast mode and 3D velocity. |

Also: [automated exam grading](https://github.com/galaxythereal/OMR-System) (99.2% accurate, used for 200+ students), a [4×4 systolic array teaching demo](https://github.com/galaxythereal/systolic_demo), a [Linux kernel monitoring module](https://github.com/galaxythereal/Kernel_Monitor), and an [open pull request to Icarus Verilog](https://github.com/steveicarus/iverilog/pull/1482).

### About

B.Sc. in Electronic Engineering (Computer Science & Engineering Program), Menoufia University, 2026: CGPA 3.57/4.00, thesis A+. Founder of the Menouf Undergraduate Research Community. Open to Physical AI, robotics perception and edge-AI roles, and to graduate research.

<sub>I also build production software: a learning platform serving 3,000+ users at the Business Development Institute (Next.js, React Native, PostgreSQL, Docker).</sub>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=galaxythereal&theme=github-dark-blue&hide_border=true" alt="GitHub streak">
</p>

<p align="left">
  <a href="https://galaxythereal.github.io">Website</a> ·
  <a href="https://linkedin.com/in/eng-mahmoud-ezzat">LinkedIn</a> ·
  <a href="mailto:mahmoudezzat.ebrahim@gmail.com">Email</a>
</p>
