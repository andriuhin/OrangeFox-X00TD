# OrangeFox Recovery (`fox_12.1`) — ASUS Zenfone Max Pro M1 (`X00TD`)

Automated GitHub Actions workflow for building unofficial **OrangeFox Recovery 12.1** with prebuilt kernels automatically extracted from official **LineageOS 24.0** (Android 17) nightly builds.

Автоматический пайплайн GitHub Actions для сборки неофициального **OrangeFox Recovery 12.1** со свежим ядром, автоматически извлекаемым из официальных ночных сборок **LineageOS 24.0** (Android 17).

---

## Features / Возможности
- **Daily Update Check / Ежедневная проверка обновлений:** Automatically checks the LineageOS API for new `X00TD` builds / Автоматически проверяет выход новых сборок для `X00TD` через API LineageOS.
- **Auto Kernel Sync / Автообновление ядра:** Extracts `Image.gz-dtb` from the latest LineageOS `boot.img` and commits it to `prebuilt/` before compiling / Извлекает свежее ядро из `boot.img` прошивки и обновляет его в `prebuilt/` перед сборкой.
- **Latest Magisk Bundled / Актуальный Magisk:** Fetches the latest official Magisk release during build / Автоматически подтягивает последнюю версию Magisk при сборке.
- **Ready-to-Flash Releases / Готовые релизы:** Publishes both `recovery.img` and flashable `.zip` to GitHub Releases / Публикует образ `recovery.img` и прошиваемый архив `.zip` в GitHub Releases.

## Device Info / Информация об устройстве
- **Device / Устройство:** ASUS Zenfone Max Pro M1 (`X00TD` / `ASUS_X00T_2`)
- **Manifest / Манифест:** `fox_12.1`
- **Kernel Source / Ядро:** Prebuilt from official LineageOS 24.0 (`Linux 4.19`)
