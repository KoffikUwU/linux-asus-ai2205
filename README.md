**ENG** | [RU](README.ru.md)

# linux-asus-ai2205

Mainline Linux `7.3.6` kernel tree for the ASUS ROG Phone 7 (`AI2205`, Qualcomm SM8550 / Snapdragon 8 Gen 2).

Imported from vanilla `7.3.6` without upstream git history, with device-specific patches applied as individual commits on top.

Related repositories:
- [rog-phone-7-mainline-linux](https://github.com/KoffikUwU/rog-phone-7-mainline-linux) — Arch Linux ARM + KDE Plasma Mobile 6 configs, rootfs builder, and bare-metal ARM64 `boot_a` shim
- [rog-phone-7-bootloader-unlock](https://github.com/KoffikUwU/rog-phone-7-bootloader-unlock) — offline bootloader unlock (`fastboot oem auth-hash_2`)

Prebuilt `vmlinuz`, `sm8550-asus-ai2205.dtb`, `.config`, and modules are available in [Releases](https://github.com/KoffikUwU/linux-asus-ai2205/releases/latest).

## Changes on top of Linux 7.3.6

- `drivers/gpu/drm/panel/panel-samsung-ams678.c` — MIPI-DSI + DSC 1.1 DRM panel driver for the Samsung AMS678 ER2 OLED (`1080x2448`, 60/90/120/144 Hz, hardware backlight). Capped at 144 Hz because 165 Hz resume from blanking is unreliable.
- `drivers/net/ipa/` — IPA v5.5 SM8550 fixes (`0x9000` SMEM filter table size, 32 KiB AP-modem RX buffer, endpoint/QMI/QSB fixes for `rmnet_ipa0`).
- `sound/soc/qcom/sc8280xp.c`, `drivers/soc/qcom/apr.c` — dual-codec and GPR probe ordering fixes for dual `CS35L45` stereo speakers on `SENARY_MI2S_RX`.
- `arch/arm64/boot/dts/qcom/sm8550-asus-ai2205.dts` — ROG Phone 7 device tree (Adreno 740, AMS678, FT5x06 touch, UFS 4.0, WCN7850 Wi-Fi/BT, modem, CS35L45 speakers, flash LED, OV13B10/OV8856 cameras, `vreg_s6g_1p8 = 1.856V`, `crypto@1dfa000` disabled and `qcom,select-utmi-as-pipe-clk` on `usb@a600000` for cable-less USB hot-plug and 547 MHz DDR scaling).
- `arch/arm64/configs/sm8550_asus_ai2205_defconfig` — full tested ARM64 config.

## Building

```bash
git clone https://github.com/KoffikUwU/linux-asus-ai2205.git
cd linux-asus-ai2205

export ARCH=arm64
export CROSS_COMPILE=aarch64-linux-gnu-

cp arch/arm64/configs/sm8550_asus_ai2205_defconfig .config
make olddefconfig
make -j$(nproc) Image.gz qcom/sm8550-asus-ai2205.dtb modules
```

Outputs:
- `arch/arm64/boot/Image.gz`
- `arch/arm64/boot/dts/qcom/sm8550-asus-ai2205.dtb`

To pack the kernel and DTB into a bootable header v4 `boot_a` image with the ARM64 shim, use `boot/build-arch-boot.sh` in [rog-phone-7-mainline-linux](https://github.com/KoffikUwU/rog-phone-7-mainline-linux).

## License

GPL-2.0 — see [COPYING](COPYING). Original upstream kernel readme is in [README](README).
