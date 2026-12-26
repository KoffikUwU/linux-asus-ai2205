<div align="center">

# 🐧 Linux Kernel `7.3.6` for ASUS ROG Phone 7 (`AI2205`)

### Mainline Kernel Tree (`SM8550` / Snapdragon 8 Gen 2) — AMS678 144 Hz OLED, IPA v5.5, AudioReach & DTS

[![Kernel](https://img.shields.io/badge/Linux%20Kernel-7.3.6%20Mainline-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://kernel.org/)
[![SoC](https://img.shields.io/badge/SoC-Qualcomm%20SM8550%20(8%20Gen%202)-3253DC?style=for-the-badge&logo=qualcomm&logoColor=white)](https://www.qualcomm.com/)
[![Device](https://img.shields.io/badge/Device-ASUS%20ROG%20Phone%207%20(AI2205)-E60012?style=for-the-badge&logo=asus&logoColor=white)](https://rog.asus.com/)
[![Release](https://img.shields.io/github/v/release/KoffikUwU/linux-asus-ai2205?style=for-the-badge&color=10B981)](https://github.com/KoffikUwU/linux-asus-ai2205/releases/latest)
[![License](https://img.shields.io/badge/License-GPL--2.0-green?style=for-the-badge)](COPYING)
[![Stars](https://img.shields.io/github/stars/KoffikUwU/linux-asus-ai2205?style=for-the-badge&color=F59E0B)](https://github.com/KoffikUwU/linux-asus-ai2205/stargazers)

**ENG** | **[RU](README.ru.md)**

---

*Dedicated mainline Linux `7.3.6` kernel source tree for the **ASUS ROG Phone 7 (`AI2205`)**, maintained cleanly on top of upstream `7.3.6` with individual commits for every hardware driver, modem fix, and Device Tree addition.*

</div>

---

## 🔗 Ecosystem Repositories

| Repository | Purpose |
| :--- | :--- |
| **[`KoffikUwU/linux-asus-ai2205`](https://github.com/KoffikUwU/linux-asus-ai2205)** *(this repo)* | Mainline Linux `7.3.6` kernel sources, custom drivers, `sm8550-asus-ai2205.dts`, defconfig & kernel releases |
| **[`KoffikUwU/rog-phone-7-mainline-linux`](https://github.com/KoffikUwU/rog-phone-7-mainline-linux)** | Arch Linux ARM + KDE Plasma Mobile 6 distribution, bare-metal ARM64 bootloader shim, configs & `boot_a` image |
| **[`KoffikUwU/rog-phone-7-bootloader-unlock`](https://github.com/KoffikUwU/rog-phone-7-bootloader-unlock)** | Offline bootloader unlock guide & reverse-engineered `fastboot oem auth-hash_2` hash calculator |

---

## ✨ Key Kernel Changes on Top of Linux `7.3.6`

- **Display (`drivers/gpu/drm/panel/panel-samsung-ams678.c`):** Native MIPI-DSI + DSC 1.1 DRM panel driver for the Samsung `AMS678` ER2 AMOLED (`1080×2448`) supporting **60 / 90 / 120 / 144 Hz** and hardware brightness control (`ae94000.dsi.0`). *(Capped at 144 Hz for reliable blank/resume stability.)*
- **4G/5G Modem Data Path (`drivers/net/ipa/`):** IPA v5.5 SM8550 fixes — `0x9000` SMEM filter table size, 32 KiB AP↔modem RX buffer, endpoint/QMI/QSB fixes for `rmnet_ipa0`.
- **Audio (`sound/soc/qcom/`, `drivers/soc/qcom/apr.c`):** `sc8280xp` dual-codec and GPR probe order fixes for dual `CS35L45` stereo speakers over `SENARY_MI2S_RX` + AudioReach.
- **Device Tree (`arch/arm64/boot/dts/qcom/sm8550-asus-ai2205.dts`):** Full ROG Phone 7 DT — Adreno 740 GPU, `AMS678` OLED, `FT5x06` touch, UFS 4.0, WCN7850 Wi-Fi 7 & Bluetooth, 4G LTE modem, `CS35L45` speakers, `white:flash` LED, `OV13B10`/`OV8856` cameras, `vreg_s6g_1p8 = 1.856 V` regulator fix, and `crypto@1dfa000` disabled to unblock `sync_state()` and **547 MHz DDR dynamic scaling**.
- **Defconfig (`arch/arm64/configs/sm8550_asus_ai2205_defconfig`):** Ready-to-build ARM64 config (`CS35L45`, `AMS678`, `FT5x06`, `OV13B10`, `OV8856`, `IPA`, `ATH12K`, `MSM DRM`, `FREEDRENO`, `QCOM_STATS`).

---

## 🛠️ Building from Source

> [!TIP]
> **Want prebuilt kernel binaries?** Download `vmlinuz`, `sm8550-asus-ai2205.dtb`, kernel modules, and `SHA256SUMS` from **[Releases (`v7.3.6-rog7-r1`)](https://github.com/KoffikUwU/linux-asus-ai2205/releases/latest)**.

```bash
git clone https://github.com/KoffikUwU/linux-asus-ai2205.git
cd linux-asus-ai2205

export ARCH=arm64
export CROSS_COMPILE=aarch64-linux-gnu-

# Load ROG Phone 7 kernel config
cp arch/arm64/configs/sm8550_asus_ai2205_defconfig .config
make olddefconfig

# Compile Image.gz, DTB, and kernel modules
make -j$(nproc) Image.gz qcom/sm8550-asus-ai2205.dtb modules

# Outputs:
#   arch/arm64/boot/Image.gz
#   arch/arm64/boot/dts/qcom/sm8550-asus-ai2205.dtb
```

To pack `Image.gz` + `sm8550-asus-ai2205.dtb` + Arch `initramfs` into a bootable `boot_a` header v4 image with the ARM64 shim, see **[`rog-phone-7-mainline-linux`](https://github.com/KoffikUwU/rog-phone-7-mainline-linux)**.

---

## 📜 License

This kernel tree is licensed under the **GNU General Public License v2.0** — see [COPYING](COPYING). For upstream Linux kernel documentation, see the original [README](README).
