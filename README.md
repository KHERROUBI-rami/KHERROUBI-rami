<p align="center">
  <img src="./assets/wired-banner.svg" alt="RAMI // KHERROUBI — LAYER:07" width="100%" />
</p>

<p align="center">
  <a href="https://kherroubi-rami.github.io/">
    <img src="https://img.shields.io/badge/PORTFOLIO-05060a?style=flat-square&labelColor=ff1744&color=05060a" alt="Portfolio" />
  </a>
  <a href="https://kherroubi-rami.github.io/Rami_Kherroubi_CV.pdf">
    <img src="https://img.shields.io/badge/CV.PDF-05060a?style=flat-square&labelColor=00f0ff&color=05060a" alt="CV PDF" />
  </a>
  <a href="https://linkedin.com/in/rami-kherroubi-6a76a23b6">
    <img src="https://img.shields.io/badge/LINKEDIN-05060a?style=flat-square&labelColor=1e293b&color=05060a" alt="LinkedIn" />
  </a>
  <a href="mailto:hanrikherroubi@gmail.com">
    <img src="https://img.shields.io/badge/MAIL-05060a?style=flat-square&labelColor=1e293b&color=05060a" alt="Email" />
  </a>
</p>

<p align="center">
  <img src="./assets/node-telemetry.svg" alt="NAVI System Telemetry" width="100%" />
</p>

---

### `01 // dmesg | grep -i experience`

```ini
[2026-09] CDS / ASAL (Oran, DZ)     :: Spaceborne Edge AI & Remote Sensing Intern
  task.1 = Multispectral registration, change detection, multi-temporal pipeline
  task.2 = SWaP-C (Size, Weight, Power, Cost) optimization for orbital compute

[2026-03] ASAL (Algiers, DZ)        :: Embedded AI & Remote Sensing Intern
  entry  = Selected after 1st Place win (Space Fundamentals & Signal Analysis)
  focus  = Deep learning, transfer learning, constrained orbital Edge AI
```

---

### `02 // ls -la /dev/projects`

| Node | Subsystem | Runtime / HW | Status |
| :--- | :--- | :--- | :--- |
| **`0x01`** | **[embedded-linux-qemu-onnx](https://github.com/KHERROUBI-rami/embedded-linux-qemu-onnx)** `ARC26-P037` | `ARM64` `Linux 6.6.0` `C11` `ONNX` | `PUBLIC` |
| **`0x02`** | **[remote-sensing](https://github.com/KHERROUBI-rami/remote-sensing)** | `PyTorch` `INT8 QDQ` `Sentinel-2` | `PUBLIC` |
| **`0x03`** | **Tri-Tiltrotor VTOL UAV** *(Capstone)* | `STM32` `FreeRTOS` `C` `JSBSim` | `PRIVATE` |
| **`0x04`** | **[rp2350-bidirectional-zerotrust](https://github.com/KHERROUBI-rami/rp2350-bidirectional-zerotrust)** | `RP2350` `C` `HMAC-SHA256` `TRNG` | `PUBLIC` |
| **`0x05`** | **AI Tree Competition — Track B** | `ConvNeXt KD` `MobileNetV3` `RPi 4` | `BENCH` |
| **`0x06`** | **[pico-voice-chatbot](https://github.com/KHERROUBI-rami/pico-voice-chatbot)** | `RP2350` `C++` `TFLite Micro` `UDP` | `PUBLIC` |
| **`0x07`** | **[LINE-FOLLOWER-ROBOT](https://github.com/KHERROUBI-rami/LINE-FOLLOWER-ROBOT)** | `ESP32` `FreeRTOS` `C` `Custom PCB` | `PUBLIC` |
| **`0x08`** | **[vending-machine](https://github.com/KHERROUBI-rami/vending-machine)** | `Arduino` `C++` `MFRC522` `EEPROM` | `PUBLIC` |

<details>
<summary><b>▸ [EXPAND] cat /var/log/benchmarks.dump</b></summary>

```diff
+ [0x01] embedded-linux-qemu-onnx (ARC26-P037)
  - No Yocto/Buildroot: custom Linux 6.6.0 + BusyBox 1.36.1 + Dropbear 2024.85
  - Char drivers: tile_drv.ko (7,440 B) & frame_drv.ko (41,072 B) -> /dev/tile, /dev/frame
  - RootFS: ~92.2 MiB / 256 MiB ext4 | Idle: 36 MB RAM, 0 swap, 3 processes
  - Zero-Python 71 KB C11 CLI (/usr/bin/infer):
    * EuroSAT INT8 (3.57 MiB): 96.74% Top-1 | 1,471 ms | 171.8 MiB RSS
    * YOLOv8n INT8 (5.32 MiB): 94.20% F1 vs FP32 | 3,905 ms | 197.2 MiB RSS
!   Caveat: 10 sequential QEMU AArch64 runs (1 vCPU TCG, 907 MB RAM, Dec 15, 2026) — emulated, not silicon.

+ [0x02] remote-sensing (EuroSAT 6-Band CubeSat)
  - Bands: B2, B3, B4, B8, B11, B12 | MobileNetV3-Large (3.25M params, opset 17)
  - FP32 ref: 12.40 MB | 97.74% Acc | 5.31 ms
  - INT8 QDQ:  3.57 MiB (3.74 MB) | 96.74% Acc | 1.40 ms median CPU (3.8x speedup)

+ [0x03] Tri-Tiltrotor VTOL UAV (Private Capstone)
  - 250 Hz FreeRTOS PID + Butterworth gyro LPF + 0°-90° stall-protected conversion corridor
  - Native libvtol.so coupled to 6-DOF JSBSim aerodynamic model + 3D PyVista telemetry

+ [0x04] rp2350-bidirectional-zerotrust
  - pico_rand TRNG nonces + SEQ/CMD_SEQ anti-replay + ct_memcmp constant-time verify
  - Hardware pico_sha256 HMAC: ~29.4 us vs ~127.9 us pure C SW (~4.3x speedup)
  - NiceGUI host verifier & live tampering/replay attack simulator

+ [0x05] AI Tree Competition — Track B
  - ConvNeXt teacher -> MobileNetV3-Large student (4.21M params), Selective Static INT8 (FP32 SE gates)
  - Raspberry Pi 4 ARM64 (8.73 MB): 95.20% 6-Condition Macro F1 | 151.81 ms mean
  - Ryzen 7 PRO 5850U (8.73 MB):    91.83% Stacked-Corruption F1 | 7.00 ms median

+ [0x06] pico-voice-chatbot
  - On-device DS-CNN (TFLite Micro, C++) + Butterworth LPF / FFT / MFCC + custom UDP stack

+ [0x07] LINE-FOLLOWER-ROBOT (FAST Competition, Feb 2026)
  - Custom PCB + deterministic FreeRTOS sensor-fusion firmware on ESP32

+ [0x08] vending-machine
  - Non-blocking millis() MFRC522 RFID + I2C LCD + EEPROM persistence + C++ PC mock suite
```

</details>

---

### `03 // cat /etc/arsenal.toml`

```toml
[languages]
core     = ["C", "C++", "Embedded C", "Python", "SQL"]
lowlevel = ["ARM Assembly", "x86 Assembly", "MATLAB"]

[systems_os]
kernel   = ["Embedded Linux (Char Drivers)", "ARM64", "QEMU", "BusyBox", "Dropbear"]
rtos_mcu = ["FreeRTOS", "STM32", "ESP32", "RP2350 (Pico 2 W)", "Raspberry Pi 4"]

[edge_ai_dsp]
runtime  = ["ONNX Runtime", "Static INT8 (QDQ)", "TinyML / TFLite Micro", "PyTorch"]
signal   = ["Knowledge Distillation", "Audio DSP (FFT, MFCC)", "Butterworth", "Remote Sensing", "SWaP-C"]

[sec_hw]
crypto   = ["Hardware SHA-256 / TRNG", "HMAC-SHA256", "Constant-Time Verification"]
tools    = ["Altium Designer", "EasyEDA", "JSBSim 6-DOF SIL", "CMake", "GDB", "Git/GitHub"]
```

---

### `04 // cat /proc/credentials`

```diff
+ [AWARD]  2025    :: 1st Place — Competition in Space Fundamentals & Signal Analysis
+ [MEMBER] ACTIVE  :: Student Affiliate Member — Royal Aeronautical Society (RAeS), UK
+ [CERT]   2026-04 :: Advanced AI for Space Applications — ASAL
+ [CERT]   2026    :: GitHub Foundations Track — DataCamp
+ [EVENT]  2026-02 :: FAST Competition — Autonomous Line Follower Robot
```

---

### `05 // telemetry --live`

<p align="center">
  <img height="158" src="https://github-readme-stats.vercel.app/api?username=KHERROUBI-rami&show_icons=true&hide_border=false&bg_color=05060a&title_color=ff1744&icon_color=00f0ff&text_color=cbd5e1&border_color=1e293b" alt="GitHub Stats" />
  <img height="158" src="https://github-readme-stats.vercel.app/api/top-langs/?username=KHERROUBI-rami&layout=compact&bg_color=05060a&title_color=ff1744&text_color=cbd5e1&border_color=1e293b" alt="Top Languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=KHERROUBI-rami&background=05060a&border=1e293b&stroke=ff1744&ring=00f0ff&fire=ff1744&currStreakNum=f1f5f9&sideNums=f1f5f9&currStreakLabel=00f0ff&sideLabels=00f0ff&dates=64748b" alt="GitHub Streak" />
</p>

<p align="center">
  <img src="./assets/wired-footer.svg" alt="EOF // SIGNAL_LOCKED" width="100%" />
</p>
