<div align="center">

# 🐧 Ядро Linux `7.3.6` для ASUS ROG Phone 7 (`AI2205`)

### Дерево Mainline-ядра (`SM8550` / Snapdragon 8 Gen 2) — AMS678 144 Гц OLED, IPA v5.5, AudioReach и DTS

[![Kernel](https://img.shields.io/badge/Linux%20Kernel-7.3.6%20Mainline-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://kernel.org/)
[![SoC](https://img.shields.io/badge/SoC-Qualcomm%20SM8550%20(8%20Gen%202)-3253DC?style=for-the-badge&logo=qualcomm&logoColor=white)](https://www.qualcomm.com/)
[![Device](https://img.shields.io/badge/Device-ASUS%20ROG%20Phone%207%20(AI2205)-E60012?style=for-the-badge&logo=asus&logoColor=white)](https://rog.asus.com/)
[![Release](https://img.shields.io/github/v/release/KoffikUwU/linux-asus-ai2205?style=for-the-badge&color=10B981)](https://github.com/KoffikUwU/linux-asus-ai2205/releases/latest)
[![License](https://img.shields.io/badge/License-GPL--2.0-green?style=for-the-badge)](COPYING)
[![Stars](https://img.shields.io/github/stars/KoffikUwU/linux-asus-ai2205?style=for-the-badge&color=F59E0B)](https://github.com/KoffikUwU/linux-asus-ai2205/stargazers)

**[ENG](README.md)** | **RU**

---

*Отдельный репозиторий исходников mainline-ядра Linux `7.3.6` для **ASUS ROG Phone 7 (`AI2205`)** с чистой историей коммитов для каждого драйвера, патча модема и Device Tree.*

</div>

---

## 🔗 Связанные репозитории проекта

| Репозиторий | Назначение |
| :--- | :--- |
| **[`KoffikUwU/linux-asus-ai2205`](https://github.com/KoffikUwU/linux-asus-ai2205)** *(текущий)* | Исходники mainline-ядра Linux `7.3.6`, драйверы, `sm8550-asus-ai2205.dts`, defconfig и релизы ядра |
| **[`KoffikUwU/rog-phone-7-mainline-linux`](https://github.com/KoffikUwU/rog-phone-7-mainline-linux)** | Дистрибутив Arch Linux ARM + KDE Plasma Mobile 6, bare-metal ARM64-шим загрузчика, конфиги и образ `boot_a` |
| **[`KoffikUwU/rog-phone-7-bootloader-unlock`](https://github.com/KoffikUwU/rog-phone-7-bootloader-unlock)** | Офлайн-гайд по разблокировке загрузчика и скрипт расчёта хеша `fastboot oem auth-hash_2` |

---

## ✨ Основные изменения поверх Linux `7.3.6`

- **Дисплей (`drivers/gpu/drm/panel/panel-samsung-ams678.c`):** нативный DRM-драйвер (MIPI-DSI + DSC 1.1) для панели Samsung `AMS678` ER2 (`1080×2448`) с режимами **60 / 90 / 120 / 144 Гц** и аппаратной подсветкой (`ae94000.dsi.0`). *(Максимум ограничен 144 Гц ради стабильного пробуждения после гашения экрана.)*
- **Модем 4G/5G (`drivers/net/ipa/`):** патчи IPA v5.5 для SM8550 — таблица фильтров SMEM `0x9000`, 32 КиБ RX-буфер AP↔модем, фиксы эндпоинтов/QMI/QSB для `rmnet_ipa0`.
- **Аудио (`sound/soc/qcom/`, `drivers/soc/qcom/apr.c`):** фиксы `sc8280xp` и порядка инициализации GPR для стереодинамиков `CS35L45` на `SENARY_MI2S_RX` + AudioReach.
- **Device Tree (`arch/arm64/boot/dts/qcom/sm8550-asus-ai2205.dts`):** полный DT для ROG Phone 7 — Adreno 740, OLED `AMS678`, тач `FT5x06`, UFS 4.0, WCN7850 Wi-Fi 7 и Bluetooth, модем 4G LTE, динамики `CS35L45`, фонарик `white:flash`, камеры `OV13B10`/`OV8856`, фикс `vreg_s6g_1p8 = 1.856 В` и отключённый `crypto@1dfa000` (разблокирует `sync_state()` и динамический сброс DDR до **547 МГц**).
- **Конфиг (`arch/arm64/configs/sm8550_asus_ai2205_defconfig`):** готовый ARM64-конфиг со всеми нужными драйверами (`CS35L45`, `AMS678`, `FT5x06`, `OV13B10`, `OV8856`, `IPA`, `ATH12K`, `MSM DRM`, `QCOM_STATS`).

---

## 🛠️ Сборка ядра из исходников

> [!TIP]
> **Нужны готовые бинарники ядра?** Скачай `vmlinuz`, `sm8550-asus-ai2205.dtb`, модули и `SHA256SUMS` на странице **[Releases (`v7.3.6-rog7-r1`)](https://github.com/KoffikUwU/linux-asus-ai2205/releases/latest)**.

```bash
git clone https://github.com/KoffikUwU/linux-asus-ai2205.git
cd linux-asus-ai2205

export ARCH=arm64
export CROSS_COMPILE=aarch64-linux-gnu-

# Подгрузить конфиг ROG Phone 7
cp arch/arm64/configs/sm8550_asus_ai2205_defconfig .config
make olddefconfig

# Собрать Image.gz, DTB и модули ядра
make -j$(nproc) Image.gz qcom/sm8550-asus-ai2205.dtb modules

# Результат:
#   arch/arm64/boot/Image.gz
#   arch/arm64/boot/dts/qcom/sm8550-asus-ai2205.dtb
```

Для упаковки `Image.gz` + `sm8550-asus-ai2205.dtb` + Arch `initramfs` в автономный образ `boot_a` (header v4 с ARM64-шимом) см. **[`rog-phone-7-mainline-linux`](https://github.com/KoffikUwU/rog-phone-7-mainline-linux)**.

---

## 📜 Лицензия

Дерево ядра распространяется по лицензии **GNU General Public License v2.0** — см. [COPYING](COPYING). Оригинальная документация ядра Linux находится в файле [README](README).
