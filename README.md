# OpenWrt + BBRv3 for Linksys WRT3200ACM

Minimal, reproducible OpenWrt firmware builds for the **Linksys WRT3200ACM** (`mvebu/cortexa9`) with **Google TCP BBRv3** enabled out of the box.

## What Is Changed From Stock OpenWrt

This build intentionally stays as close as possible to official upstream OpenWrt releases (`openwrt/openwrt`):

- **BBRv3 Kernel Patch:** Applies the `bbr3` patch from [CachyOS/kernel-patches](https://github.com/CachyOS/kernel-patches) (sourced from [google/bbr](https://github.com/google/bbr/tree/v3)) to the target Linux kernel (`6.12` on `openwrt-25.12`, `6.6` on `openwrt-24.10`), replacing `bytes / mss_now` with `div_u64(bytes, mss_now)` in `bbr_tso_segs_generic()` for 32-bit ARM compatibility.
- **Kernel Config:** Builds `CONFIG_TCP_CONG_BBR=y`, `CONFIG_DEFAULT_BBR=y`, and `CONFIG_NET_SCH_FQ=y` directly into the kernel.
- **Sysctl Defaults:** Includes `/etc/sysctl.d/99-bbr3.conf` with:
  ```ini
  net.core.default_qdisc = fq
  net.ipv4.tcp_congestion_control = bbr
  ```
- **Packages:** Only the standard `luci` web interface is added on top of the default target profile—no third-party feeds or extra packages.

## Download & Installation

1. Download the firmware from the [Releases](../../releases) page and verify its checksum against `sha256sums`.
2. **Back up your current configuration** before upgrading (`System -> Backup / Flash Firmware`).
3. Flash the image:
   - **Upgrading from OpenWrt:** use `*-squashfs-sysupgrade.bin`.
   - **Installing from stock Linksys firmware:** use `*-squashfs-factory.img`.

> **Note:** The WRT3200ACM uses a dual-partition layout. If a flashed image fails to boot, power-cycling the router 3 times switches back to the previous working partition.

> **Kernel Module Compatibility:** Because the kernel is patched with BBRv3, its `vermagic` differs from official OpenWrt builds. Standard user-space packages install normally from upstream repositories, while external `kmod-*` packages should match this build's kernel.

## Verification

After flashing, SSH into the router and confirm BBR and `fq` are active:

```sh
sysctl net.ipv4.tcp_congestion_control
# Expected: net.ipv4.tcp_congestion_control = bbr

sysctl net.core.default_qdisc
# Expected: net.core.default_qdisc = fq

cat /proc/sys/net/ipv4/tcp_available_congestion_control
```

## Building Yourself

Trigger the **Build OpenWrt WRT3200ACM (BBRv3)** workflow from the **Actions** tab, select the desired OpenWrt branch (`openwrt-25.12` by default, or `openwrt-24.10` / `main`), and run it.

## Credits

- [OpenWrt](https://github.com/openwrt/openwrt)
- [Google BBR](https://github.com/google/bbr)
- [CachyOS Kernel Patches](https://github.com/CachyOS/kernel-patches)
