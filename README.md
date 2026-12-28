# Zhengyang Dong (董正阳)

**Robotics Software Engineer** — Manipulation, Visual Servoing, Inverse Kinematics & Real-Hardware Teleoperation  
Shanghai, China · [Portfolio](https://al-1s.top/portfolio/) · [Email](mailto:dongzhengyang114@gmail.com)

I build deterministic control, visual servoing, kinematic calibration, and safety-bounded teleoperation systems for real robots—focusing on the gap between open-source prototypes and reliable physical deployment (gravity sag, IR depth holes, zoom defocus, tracking dropouts, and vendor SDK fragmentation).

---

## Selected Real-Hardware Systems

| Repository | Problem & Architecture | Measured Real-Hardware Results |
| :--- | :--- | :--- |
| **[carm-open-vocab-servo](https://github.com/0X30EF9/carm-open-vocab-servo)** | Open-vocab (SAM3) 4-DoF Eye-in-Hand manipulation, hollow-ring rim grasp planning, and dual-target visual-servo + force-guarded assembly on CVTE CARM A3 + Aurora 930. | Diagnosed `~6.5 mm` gravity-sag ceiling via $AX=XB$ rotation invariant (`2.51°`); self-leveled to `0.0000°`; grasped unseen IR-absorbing black tape (`69.6%` depth holes) on try #1; **`~1.5 mm` clearance peg-in-hole** seated flush (`\|dXY\| = 0.21 mm`, `\|dFz\| = 0.63 N`). |
| **[platform_ik](https://github.com/0X30EF9/platform_ik)** | Hardware-agnostic Pinocchio analytic LM position IK, QP velocity IK, ArUco 6D kinematic self-calibration, and `0.113 ms` self-collision checking across 7 robot morphologies. | Identified exact CVTE CARM A3 analytic URDF from controller probes (**`0.00297 mm`** mean FK err over 100 poses); LM IK **`0.140 ms`** median (`7.0×` faster than vendor WS IK); real-arm 50 Hz Cartesian circle radial err **`0.404 mm`** mean (`0.429 mm` RMSE). **115+ unit tests.** |
| **[b2-ptz-visual-servo](https://github.com/0X30EF9/b2-ptz-visual-servo)** | Hardware-agnostic SLAM 6DoF feedforward + depth-free RGB IBVS (6D spatial fingerprint registry, dual-mask NCC ambiguity rejection, regression revert guard, adaptive focus settle). | **Unitree B2 10× patrol (91 intercepts / 48 servos)**: **`40` improved / `0` regressed**, median err `268.4 → 20.0 px` (`-92.5%`), cycle time `-36.5%`. **Cross-platform 6-DoF CARM A3 wrist `(J4, J5)`**: unmodified core converged **3/3 in 2 moves** (`90.9–156.7 px → 2.3–3.4 px`, `-96.3%` to `-98.1%`). **171 unit tests.** |
| **[vr_pose_bridge](https://github.com/0X30EF9/vr_pose_bridge)** | Real-time 100 Hz dual-arm/single-arm teleoperation bridge (64-node mocap & Unity/OpenXR JSON UDP) with publication-boundary safety state machine and `platform_ik` backend. | End-to-end Unity UDP → parse → clutch re-anchor → `platform_ik` LM → safety guards **`0.513 ms`** median (`0.0000 rad` re-anchor jump, tracking-loss latch verified); live 50 Hz CARM A3 6-DoF streaming (**`3.692 mm / 0.563°`** lag-comp RMSE, `0.252°` post-settle re-anchor continuity). |
| **[rk3566-qwen-npu-prefill](https://github.com/0X30EF9/rk3566-qwen-npu-prefill)** | Edge LLM inference on 2 GB RAM RK3566 via C++ `LD_PRELOAD` intercepting `ggml_mul_mat` into RKNN MatMul NPU API with DMA budgeting and L2 error fallback. | 0.5B 24-layer 393-token prefill **`29.20 s → 8.20 s`**; 1.5B `Q4_0` resident service with `systemd` prefix cache achieves **`1.02–1.49 s`** TTFT on structured ROS diagnostic events. |

---

## Hardware Validation Snapshots

| 1.5 mm Clearance Peg-in-Hole (`carm-open-vocab-servo`) | Field Ultrasonic Flowmeter Open-Loop vs Visual Servo (`b2-ptz-visual-servo`) |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/0X30EF9/carm-open-vocab-servo/main/assets/videos/insert_1_5mm_hole.gif" alt="1.5mm clearance peg-in-hole real-hardware insertion demo" width="280" /> | <img src="https://raw.githubusercontent.com/0X30EF9/b2-ptz-visual-servo/main/captures/field_20261214/field_flowmeter_before_after.jpg" alt="Real-field ultrasonic flowmeter open-loop vs visual servo comparison" width="480" /> |

---

## Core Technical Stack

- **Kinematics & Control**: Pinocchio (analytic LM / QP velocity IK), OMPL, Coal, 6D kinematic self-calibration, Eye-in-Hand $AX=XB$ hand-eye calibration, depth-free RGB IBVS, force-guarded insertion.
- **Robotics Systems**: ROS 2 Humble, Nav2 (MPPI / DWB), Cartographer, FAST-LIO, hardware abstraction layers (Unitree B2, DeepRobotics X30 Pro, CVTE CARM A3, Hikmicro PTZ, UAV TCP/CAN sessions).
- **Systems & Edge**: C++17, Python, Linux (`systemd`, Unix Socket, TCP/UDP, CAN/RS485), Docker, Jetson Orin Nano, RK3566 (RKNN NPU / `llama.cpp`), NXP i.MX93, STM32.
