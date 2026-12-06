# LineageOS 16.0 (Android 9 Pie) for Samsung Galaxy A7 2016 (`SM-A710F` / `a7xelte`)

Unofficial LineageOS 16.0 local manifest, device/kernel/vendor trees, build patch, and prebuilt ROM release for the **Samsung Galaxy A7 (2016)** (`a7xelte`, Exynos 7580 Octa, Mali-T720 MP2, 3 GB RAM, Dual-SIM).

Tested on `SM-A710F` (`hw_rev=3`, bootloader `A710FXXS2CTJ3`, baseband `A710FXXU2CRK1`).

---

## Repositories (`lineage-16.0`)

| Component | Repository |
| :--- | :--- |
| Local Manifest & Releases | [malanchukmaksim2007-arch/local_manifests](https://github.com/malanchukmaksim2007-arch/local_manifests) |
| Device Tree (`a7xelte`) | [malanchukmaksim2007-arch/android_device_samsung_a7xelte](https://github.com/malanchukmaksim2007-arch/android_device_samsung_a7xelte) |
| Common Device Tree (`universal7580-common`) | [malanchukmaksim2007-arch/android_device_samsung_universal7580-common](https://github.com/malanchukmaksim2007-arch/android_device_samsung_universal7580-common) |
| Kernel (`universal7580`, Linux 3.10) | [malanchukmaksim2007-arch/android_kernel_samsung_universal7580](https://github.com/malanchukmaksim2007-arch/android_kernel_samsung_universal7580) |
| Vendor Blobs (`a7xelte`, `A710FXXU2CRK1`) | [malanchukmaksim2007-arch/proprietary_vendor_samsung_a7xelte](https://github.com/malanchukmaksim2007-arch/proprietary_vendor_samsung_a7xelte) |

---

## Key Fixes & Optimizations

- **Capacitive Touchkeys (Back & Recents):** Backported LineageOS `773724a3` to remove the conflicting `touchkey2@21` (`abov,mc96ft16xx`) DTS entry on `exynos7580-a7xelte_eur_open_{01,03,08}.dts`, eliminating the `gpa0-3` pinctrl/GPIO collision with `abov-touchkey-ft1804` (`4-0020`).
- **Camera (`fimc-is2`) & Native Face Detection:** Uses 100% unmodified stock `fimc-is2` driver paired with authentic `SM-A710F` camera firmware (`fimc_is_fd.bin`, `fimc_is_fw2_3l2.bin`, `setfile_3l2.bin`), restoring TrustZone-verified native Face Detection (`[VRA][F12]bypass : 0`) without crashes or workarounds.
- **CPU `PowerHAL` & Smoothness:** Fixed `cpufreq_interactive` sysfs permissions (`0660`/`0220`) and `change_sysfs_owner()` for `CONFIG_SOC_EXYNOS7580` plus boot-time `chown` for `cpu4` in `init.samsungexynos7580.rc`, eliminating `PowerHAL` `EACCES` errors across hotplug events.
- **Mali-T720 MP2 GPU Tuning:** Raised `GPU_MAX_CLOCK_REVISION_0` from 668 MHz to 734 MHz (within ASV table and stock thermal throttling), tuned DVFS start/highspeed/thresholds and `GPU_RUNTIME_PM_DELAY_TIME` (50 ms → 2000 ms) with `power_policy = demand` — delivering ~1% UI jank (7–8 ms median frame time) while still idling cleanly at `0 MHz` (~36–38 °C).
- **SurfaceFlinger & 3 GB RAM Profile:** Enabled `debug.sf.latch_unsignaled=1`, `max_frame_buffer_acquired_buffers=3`, proper 3 GB RAM Dalvik heap (`192m`/`512m`), 3300 mAh `power_profile.xml`, Dual-SIM PLMN tables, Wi-Fi P2P, NFC, and Bluetooth device name (`Galaxy A7 (6)`).
- **Broadcom BCM47520 GPS (LTO + SUPL v2 TLS):** Configured Android 9 `config_gpsParameters` overlay with working `gllto1/gllto2.glpals.com` 4-day LTO XTRA servers for automatic `/data/system/gps/lto2.dat` updates, and set `SuplServer`/`SuplPort` directly in `gps.xml` so `gps.universal7580.so` preserves `SuplTlsEnable="true"`, `TLSv1_2`, `SuplVersion="2"`, and `SuplGlonassCapable="true"`.
- **Built-in Root & Security:** Compiled with LineageOS built-in `su` (`WITH_SU=true`, toggleable in Developer Options) and standard `ro.adb.secure=1`.

---

## Prebuilt ROM Download

Download the latest signed flashable zip from **[GitHub Releases](https://github.com/malanchukmaksim2007-arch/local_manifests/releases)**.

### Latest Release (`2026-12-06` — `v1.1-20261206`)
- **File:** `lineage-16.0-20261206-UNOFFICIAL-a7xelte.zip` (430 MB)
- **MD5:** `05deda2e8fdcdf376f0807182a916f4d`
- **SHA256:** `767945339a6e3280c32755c4a33e6fdcd2746bccd2bac662a05a2a6a093c7665`

### Flashing Instructions (Lineage Recovery / TWRP)
1. Boot into custom recovery (Lineage Recovery or TWRP for `a7xelte`).
2. *(Clean install)* Perform **Factory Reset / Wipe Data, Cache, Dalvik/ART Cache**. *(Dirty flash from an earlier build of this ROM)* Wipe Cache/Dalvik only.
3. Flash `lineage-16.0-20261206-UNOFFICIAL-a7xelte.zip` (from MicroSD, internal storage, or `adb sideload`).
4. Optionally flash OpenGApps ARM64 9.0 (Pico/Nano) before first boot.
5. Reboot to system.

---

## Building from Source

```bash
# 1. Initialize LineageOS 16.0 repo
mkdir -p ~/android/lineage16 && cd ~/android/lineage16
repo init -u https://github.com/LineageOS/android.git -b lineage-16.0

# 2. Add this local manifest
mkdir -p .repo/local_manifests
curl -fsSL https://raw.githubusercontent.com/malanchukmaksim2007-arch/local_manifests/lineage-16.0/universal7580.xml \
  -o .repo/local_manifests/universal7580.xml

# 3. Sync sources
repo sync -c --no-clone-bundle --no-tags -j$(nproc)

# 4. Apply required SELinux permissive patch to system/core
curl -fsSL https://raw.githubusercontent.com/malanchukmaksim2007-arch/local_manifests/lineage-16.0/patches/system_core_selinux_permissive.patch \
  | git -C system/core apply

# 5. Build
source build/envsetup.sh
export USE_CCACHE=1
export WITH_SU=true
lunch lineage_a7xelte-userdebug
mka bacon -j$(nproc)
```

---

## Credits

- **LineageOS Team** and the Exynos 7580 (`universal7580`) maintainers
- **TheMuppets** for Samsung proprietary vendor repositories
