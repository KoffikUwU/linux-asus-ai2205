[ENG](README.md) | **RU**

# linux-asus-ai2205

Дерево mainline-ядра Linux `7.3.6` для ASUS ROG Phone 7 (`AI2205`, Qualcomm SM8550 / Snapdragon 8 Gen 2).

За основу взято чистое ядро `7.3.6` (без старой истории коммитов), поверх отдельными коммитами наложены патчи под железо ROG Phone 7.

Связанные репозитории:
- [rog-phone-7-mainline-linux](https://github.com/KoffikUwU/rog-phone-7-mainline-linux) — дистрибутив Arch Linux ARM + KDE Plasma Mobile 6, конфиги, скрипты сборки и ARM64-шим для `boot_a`
- [rog-phone-7-bootloader-unlock](https://github.com/KoffikUwU/rog-phone-7-bootloader-unlock) — офлайн-разблокировка загрузчика (`fastboot oem auth-hash_2`)

Готовые `vmlinuz`, `sm8550-asus-ai2205.dtb`, `.config` и модули лежат в [Releases](https://github.com/KoffikUwU/linux-asus-ai2205/releases/latest).

## Что изменено поверх Linux 7.3.6

- `drivers/gpu/drm/panel/panel-samsung-ams678.c` — DRM-драйвер MIPI-DSI + DSC 1.1 для OLED-панели Samsung AMS678 ER2 (`1080x2448`, 60/90/120/144 Гц, подсветка). 165 Гц убраны, т.к. панель нестабильно выходит из гашения экрана на 165 Гц.
- `drivers/net/ipa/` — патчи IPA v5.5 под SM8550 (размер таблицы SMEM `0x9000`, 32 КиБ RX-буфер AP-модем, фиксы эндпоинтов/QMI/QSB для `rmnet_ipa0`).
- `sound/soc/qcom/sc8280xp.c`, `drivers/soc/qcom/apr.c` — фиксы порядка пробинга GPR и dual-codec для двух усилителей `CS35L45` на `SENARY_MI2S_RX`.
- `arch/arm64/boot/dts/qcom/sm8550-asus-ai2205.dts` — DTS для ROG Phone 7 (Adreno 740, AMS678, тач FT5x06, UFS 4.0, WCN7850 Wi-Fi/BT, модем, динамики CS35L45, фонарик, камеры OV13B10/OV8856, `vreg_s6g_1p8 = 1.856 В`, отключённый `crypto@1dfa000` и `qcom,select-utmi-as-pipe-clk` на `usb@a600000` для горячего USB без кабеля и сброса DDR до 547 МГц).
- `arch/arm64/configs/sm8550_asus_ai2205_defconfig` — рабочий конфиг под ARM64.

## Сборка

```bash
git clone https://github.com/KoffikUwU/linux-asus-ai2205.git
cd linux-asus-ai2205

export ARCH=arm64
export CROSS_COMPILE=aarch64-linux-gnu-

cp arch/arm64/configs/sm8550_asus_ai2205_defconfig .config
make olddefconfig
make -j$(nproc) Image.gz qcom/sm8550-asus-ai2205.dtb modules
```

На выходе:
- `arch/arm64/boot/Image.gz`
- `arch/arm64/boot/dts/qcom/sm8550-asus-ai2205.dtb`

Упаковать ядро и DTB в загрузочный `boot_a` (header v4 с ARM64-шимом) можно скриптом `boot/build-arch-boot.sh` из [rog-phone-7-mainline-linux](https://github.com/KoffikUwU/rog-phone-7-mainline-linux).

## Лицензия

GPL-2.0 — см. [COPYING](COPYING). Оригинальный README ядра лежит в [README](README).
