# SELinux Policy Xiaomi — Redmi Pad SE (`xun`)

Kebijakan SELinux bersama Xiaomi (`device/xiaomi/sepolicy`) yang diadaptasi untuk **LineageOS 24.0 (Android 17 / `BOARD_API_LEVEL 202604`)** dalam mode **Enforcing** pada Xiaomi Redmi Pad SE (`xun`).

> Manifest lokal & panduan build: [utrcepu/local_manifests](https://github.com/utrcepu/local_manifests) · Halaman rilis: [utrcepu.github.io](https://utrcepu.github.io/)

## Struktur Direktori

| Direktori / File | Peran |
| :--- | :--- |
| `SEPolicy.mk` | Registrasi `SYSTEM_EXT_PUBLIC/PRIVATE_SEPOLICY_DIRS` & `BOARD_VENDOR_SEPOLICY_DIRS` |
| `public/` | Atribut dan definisi HAL publik Xiaomi (`displayfeature`, `touchfeature`, device types) |
| `private/` | Konteks & aturan `system_ext` (`permissioncontroller_app`, `file_contexts`, `property_contexts`) |
| `private/compat/202504/202504.ignore.cil` | Daftar pengecualian kompatibilitas Android 17 (`202604`) terhadap snapshot API `202504` |
| `vendor/` | Aturan domain vendor Xiaomi/QTI (`audio`, `camera`, `display`, `health`, `thermal`, `touch`, `usb`, `wcnss`, dll.) |

## Penyesuaian Android 17 (`202604`)

Commit `502cd2a` menyesuaikan policy agar lolos `sepolicy_neverallows` Treble Android 17 tanpa mode permissive:

- Melengkapi `private/compat/202504/202504.ignore.cil` (14 tipe baru/vendor).
- Merapikan aturan yang melanggar `neverallow` pada:
  - `vendor/hal_citsensorservice_xiaomi.te`
  - `vendor/hal_display_config.te`
  - `vendor/hal_displayfeature_xiaomi.te`
  - `vendor/platform_app.te`
  - `vendor/radio.te`

Aturan khusus perangkat `xun` (misalnya node IIO `vendor_sysfs_iio`, `hal_power_default` ↔ `hal_graphics_composer` `IDisplayConfig`, `hal_health_default`, `/proc/tp_gesture`) ditempatkan di `device/xiaomi/xun/sepolicy/vendor/` agar repo ini tetap bersih dan modular.

## Repositori Terkait

- Device tree: [utrcepu/android_device_xiaomi_xun](https://github.com/utrcepu/android_device_xiaomi_xun)
- Kernel prebuilt: [utrcepu/android_device_xiaomi_xun-kernel](https://github.com/utrcepu/android_device_xiaomi_xun-kernel)
- Vendor blobs: [utrcepu/android_vendor_xiaomi_xun](https://github.com/utrcepu/android_vendor_xiaomi_xun)
