<!-- Header Banner -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:0f2f3c,100:0d1117&height=175&section=header&text=Rami%20Kherroubi&fontSize=42&fontColor=e6edf3&animation=fadeIn&fontAlignY=38&desc=Embedded%20Systems%20%26%20Edge%20AI%20Engineer%20(Student)%20%E2%80%A2%20NHSAST%20%E2%80%A2%202x%20ASAL%20Intern&descAlignY=62&descSize=15&descColor=22d3ee" alt="Rami Kherroubi Header" />
</p>

<!-- Typing Subtitle -->
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=15&duration=2800&pause=1000&color=22D3EE&center=true&vCenter=true&width=640&lines=ARM64+Embedded+Linux+%26+Character+Device+Drivers;Zero-Python+C11+ONNX+Runtime+%26+Static+INT8+(QDQ);SWaP-C+Edge+AI+for+Spaceborne+Remote+Sensing;FreeRTOS+Flight+Control+%26+RP2350+Zero-Trust+Security" alt="Engineering Focus" />
</p>

<!-- Quick Links -->
<p align="center">
  <a href="https://kherroubi-rami.github.io/">
    <img src="https://img.shields.io/badge/Portfolio-kherroubi--rami.github.io-0d1117?style=flat-square&logo=githubpages&logoColor=22d3ee&labelColor=161b22" alt="Portfolio" />
  </a>
  <a href="https://linkedin.com/in/rami-kherroubi-6a76a23b6">
    <img src="https://img.shields.io/badge/LinkedIn-rami--kherroubi-0a66c2?style=flat-square&labelColor=161b22" alt="LinkedIn" />
  </a>
  <a href="mailto:hanrikherroubi@gmail.com">
    <img src="https://img.shields.io/badge/Email-hanrikherroubi%40gmail.com-0d1117?style=flat-square&logo=gmail&logoColor=22d3ee&labelColor=161b22" alt="Email" />
  </a>
</p>

---

### About Me

Autonomous & Embedded Systems Engineering student (**2CS**) at **NHSAST** (Sidi Abdellah, Algiers), building deterministic low-level systems from kernel drivers to quantized neural runtimes for aerospace and robotics.

* Two-time intern at the **Algerian Space Agency (ASAL)** & **Satellite Development Center (CDS)** — remote sensing pipelines & SWaP-C optimization
* **1st Place Winner**, Competition in Space Fundamentals and Signal Analysis (2025)
* **Student Affiliate Member**, Royal Aeronautical Society (RAeS), UK
* **Languages:** Arabic (Native) · English (Intermediate–Advanced) · French (Intermediate)

---

### Experience

* **Spaceborne Edge AI & Remote Sensing Intern** — Satellite Development Center (CDS) / ASAL, Oran *(Sep 2026)*
  * Built a remote sensing image processing pipeline (registration, change detection, multi-temporal analysis) optimized for spaceborne SWaP-C constraints.
* **Embedded AI & Remote Sensing Intern** — Algerian Space Agency (ASAL), Algiers *(Mar 2026)*
  * Selected after winning 1st place in space fundamentals and signal analysis; trained in deep learning, transfer learning, and orbital Edge AI.

---

### Selected Engineering Projects

| Project | Stack | Highlights / Verified Metrics |
| :--- | :--- | :--- |
| **[embedded-linux-qemu-onnx](https://github.com/KHERROUBI-rami/embedded-linux-qemu-onnx)** *(ARC26-P037)* | `ARM64` `Linux 6.6.0` `C11` `ONNX` | Custom stack (no Yocto/Buildroot), BusyBox 1.36.1, Dropbear 2024.85, `/dev/tile` & `/dev/frame` char drivers, `~92.2 MiB` ext4 rootfs, `36 MB` idle RAM. Zero-Python `71 KB` C11 CLI: **96.74%** EuroSAT INT8 Top-1 (`1,471 ms` QEMU TCG) & **94.20%** F1 vs FP32 YOLOv8n (`3,905 ms` QEMU TCG). |
| **[remote-sensing](https://github.com/KHERROUBI-rami/remote-sensing)** | `PyTorch` `ONNX INT8` `Sentinel-2` | 6-band MobileNetV3-Large (`B2,B3,B4,B8,B11,B12`, 3.25M params, opset 17). Static INT8 (QDQ): **3.57 MiB**, **1.40 ms** median CPU latency (**3.8×** speedup), **96.74%** accuracy (vs FP32 `12.40 MB`, `97.74%`, `5.31 ms`). |
| **Tri-Tiltrotor VTOL UAV** *(Private Capstone)* | `STM32` `FreeRTOS` `C` `JSBSim` | Decoupled **250 Hz** flight controller, Butterworth gyro LPF, `0°–90°` stall-protected conversion corridor, rear lift shutdown. Native `libvtol.so` coupled to 6-DOF JSBSim + 3D PyVista visualization. |
| **[rp2350-bidirectional-zerotrust](https://github.com/KHERROUBI-rami/rp2350-bidirectional-zerotrust)** | `RP2350` `C` `HMAC-SHA256` `Python` | Hardware TRNG (`pico_rand`), monotonic anti-replay counters (`SEQ`/`CMD_SEQ`), `ct_memcmp`, NiceGUI attack-simulation dashboard. Hardware `pico_sha256`: **~29.4 µs** vs **~127.9 µs** SW (**~4.3×** speedup). |
| **AI Tree Competition (Track B)** | `MobileNetV3` `ConvNeXt KD` `RPi 4` | Selective Static INT8 (FP32 SE gates), `8.73 MB`. **95.20% Macro F1** on Raspberry Pi 4 ARM64 (`151.81 ms` mean); `7.00 ms` median / `91.83%` stacked-corruption F1 on Ryzen 7 PRO 5850U. |
| **[pico-voice-chatbot](https://github.com/KHERROUBI-rami/pico-voice-chatbot)** | `RP2350` `C++` `TFLite Micro` `UDP` | On-device DS-CNN voice assistant with real-time audio DSP (Butterworth LPF, FFT, MFCC) and custom UDP streaming stack. |
| **[LINE-FOLLOWER-ROBOT](https://github.com/KHERROUBI-rami/LINE-FOLLOWER-ROBOT)** | `ESP32` `FreeRTOS` `C` `PCB` | Custom PCB & deterministic FreeRTOS sensor-fusion firmware built for the FAST Competition *(Feb 2026)*. |
| **[vending-machine](https://github.com/KHERROUBI-rami/vending-machine)** | `Arduino` `C++` `MFRC522` `EEPROM` | Non-blocking (`millis()`) RFID prepaid service controller with EEPROM persistence and C++ PC hardware-mocking test suite. |

> *Note: `embedded-linux-qemu-onnx` timings were measured across 10 sequential runs in QEMU AArch64 (1 vCPU TCG, 907 MB visible RAM, Dec 15, 2026) — emulated benchmarks, not physical silicon.*

---

### Tech Stack & Tools

**Languages**
<p align="left">
  <img src="https://img.shields.io/badge/C-161b22?style=flat-square&logo=c&logoColor=22d3ee" />
  <img src="https://img.shields.io/badge/C%2B%2B-161b22?style=flat-square&logo=cplusplus&logoColor=22d3ee" />
  <img src="https://img.shields.io/badge/Embedded%20C-161b22?style=flat-square&logoColor=22d3ee" />
  <img src="https://img.shields.io/badge/Python-161b22?style=flat-square&logo=python&logoColor=22d3ee" />
  <img src="https://img.shields.io/badge/SQL-161b22?style=flat-square" />
  <img src="https://img.shields.io/badge/ARM%20Assembly-161b22?style=flat-square" />
  <img src="https://img.shields.io/badge/x86%20Assembly-161b22?style=flat-square" />
  <img src="https://img.shields.io/badge/MATLAB-161b22?style=flat-square" />
</p>

**Embedded Systems & OS**
<p align="left">
  <img src="https://img.shields.io/badge/Embedded%20Linux-161b22?style=flat-square&logo=linux&logoColor=22d3ee" />
  <img src="https://img.shields.io/badge/Kernel%20Drivers-161b22?style=flat-square" />
  <img src="https://img.shields.io/badge/ARM64-161b22?style=flat-square&logo=arm&logoColor=22d3ee" />
  <img src="https://img.shields.io/badge/QEMU-161b22?style=flat-square&logo=qemu&logoColor=22d3ee" />
  <img src="https://img.shields.io/badge/FreeRTOS-161b22?style=flat-square" />
  <img src="https://img.shields.io/badge/BusyBox%20%26%20Dropbear-161b22?style=flat-square" />
  <img src="https://img.shields.io/badge/STM32-161b22?style=flat-square&logo=stmicroelectronics&logoColor=22d3ee" />
  <img src="https://img.shields.io/badge/ESP32-161b22?style=flat-square&logo=espressif&logoColor=22d3ee" />
  <img src="https://img.shields.io/badge/RP2350%20%2F%20RPi%204-161b22?style=flat-square&logo=raspberrypi&logoColor=22d3ee" />
</p>

**Edge AI, Simulation & Signal Processing**
<p align="left">
  <img src="https://img.shields.io/badge/ONNX%20Runtime-161b22?style=flat-square&logo=onnx&logoColor=22d3ee" />
  <img src="https://img.shields.io/badge/PyTorch-161b22?style=flat-square&logo=pytorch&logoColor=22d3ee" />
  <img src="https://img.shields.io/badge/Static%20INT8%20(QDQ)-161b22?style=flat-square" />
  <img src="https://img.shields.io/badge/TFLite%20Micro%20%2F%20TinyML-161b22?style=flat-square" />
  <img src="https://img.shields.io/badge/JSBSim%206--DOF%20SIL-161b22?style=flat-square" />
  <img src="https://img.shields.io/badge/Audio%20DSP%20(FFT%2C%20MFCC)-161b22?style=flat-square" />
  <img src="https://img.shields.io/badge/Remote%20Sensing-161b22?style=flat-square" />
  <img src="https://img.shields.io/badge/SWaP--C-161b22?style=flat-square" />
</p>

**Security & Hardware Tools**
<p align="left">
  <img src="https://img.shields.io/badge/HMAC--SHA256-161b22?style=flat-square" />
  <img src="https://img.shields.io/badge/Hardware%20TRNG-161b22?style=flat-square" />
  <img src="https://img.shields.io/badge/Altium%20Designer-161b22?style=flat-square&logo=altiumdesigner&logoColor=22d3ee" />
  <img src="https://img.shields.io/badge/EasyEDA-161b22?style=flat-square" />
  <img src="https://img.shields.io/badge/CMake-161b22?style=flat-square&logo=cmake&logoColor=22d3ee" />
  <img src="https://img.shields.io/badge/GDB-161b22?style=flat-square" />
  <img src="https://img.shields.io/badge/Git-161b22?style=flat-square&logo=git&logoColor=22d3ee" />
  <img src="https://img.shields.io/badge/GitHub-161b22?style=flat-square&logo=github&logoColor=22d3ee" />
</p>

---

### Certifications & Recognition

* **Advanced AI for Space Applications** — Algerian Space Agency (ASAL), *Apr 2026*
* **GitHub Foundations Track** — DataCamp, *2026*
* **FAST Competition** — Autonomous Line Follower Robot Participant, *Feb 2026*

---

### GitHub Stats

<p align="center">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=KHERROUBI-rami&show_icons=true&hide_border=false&bg_color=0d1117&title_color=22d3ee&icon_color=22d3ee&text_color=e6edf3&border_color=1e293b" alt="GitHub Stats" />
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=KHERROUBI-rami&layout=compact&bg_color=0d1117&title_color=22d3ee&text_color=e6edf3&border_color=1e293b" alt="Top Languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=KHERROUBI-rami&background=0d1117&border=1e293b&stroke=22d3ee&ring=22d3ee&fire=22d3ee&currStreakNum=e6edf3&sideNums=e6edf3&currStreakLabel=22d3ee&sideLabels=22d3ee&dates=9ca3af" alt="GitHub Streak" />
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:0f2f3c,100:0d1117&height=90&section=footer" alt="Footer" />
</p>
