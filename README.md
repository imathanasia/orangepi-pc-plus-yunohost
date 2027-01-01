![Orange Pi PC Plus — Debian 13 + YunoHost 13](hero.png)

# Orange Pi PC Plus — Turnkey Self-Hosted Linux

**For sale / ready-to-flash image:** Debian 13 (trixie) armhf for the Xunlong Orange Pi PC Plus (Allwinner H3, 1 GB RAM, 8 GB eMMC), with a 7.4 edge kernel, Crust SCP deep suspend, working single-phy Wi-Fi, and **YunoHost 13 pre-installed** (668 native apps). Download → unpack → flash → boot. No installs, no setup marathons.

## What's inside
- **Kernel / boot**: `7.4.0-edge-sunxi`, U-Boot 2026.10 with embedded **Crust v0.6.10000 SCP** (PSCIv1.1, `s2idle [deep]`, `rtcwake`), `CONFIG_SUN6I_MSGBOX=y`, real `/boot/uInitrd` (boots from SD **or** eMMC unattended), `root=UUID=…`, clean fstab.
- **Hardware**: RTL8189FTV SDIO Wi-Fi with **single phy** (`wlan0`, phantom `wlan1` removed), 100 Mbps `end0` (DHCP), HDMI 1920x1080p60, UART0 115200 console, IR receiver, sound, zram 25% swap + 50 MB `/var/log`, journald 50 MB, `/tmp` tmpfs, ondemand governor with 60/70/85 °C thermal trips, `fstrim.timer`.
- **Apps**: YunoHost 13.0.12 installed, mail trimmed/disabled, diagnosis clean, 668-app catalog. No Docker tax.
- **Noob-friendly**: DSM-styled quick-start page at `http://<DHCP-IP>/` with buttons to YunoHost Admin and User Portal that work by IP on any network (no `.local` needed). `opi-help` lists CLI tools: `opi-wifi`, `opi-emmc`, `opi-apps`, `opi-net`, `opi-suspend`, `opi-status`, `opi-diag`, `opi-config-export`.
- **MOTD**: live status (CPU temp, freq, mem, zram, disk, failed units, Wi-Fi, suspend) + `Author: imathanasia — https://github.com/imathanasia`.

## First boot
1. Download the `.img.xz` from **Releases** and unpack.
2. Flash to SD or eMMC with plain `dd` (never `armbian-install`; **never** `/dev/mmcblk1` — that's the SDIO Wi-Fi):
   ```bash
   xz -dc orange-pi-pc-plus-yunohost.img.xz | sudo dd of=/dev/sdX bs=4M status=progress conv=fsync
   ```
   On the running board, `opi-emmc <image.img.xz>` installs to internal eMMC with a unique rootfs UUID.
3. Boot, find the DHCP IP on your router, open `http://<IP>/`.

**Defaults** (change after first login): SSH root `orangepi`; YunoHost admin `opiadmin` / `orangepi` at `https://<IP>/yunohost/admin`. Hostname `orangepipcplus`, DHCP on all networks.

## Known limitations
- 100 Mbps Ethernet only (H3 hardware limit); no Bluetooth on this board.
- Onboard PCB Wi-Fi antenna has short range (stronger AP / external antenna helps).
- 7.3 GiB eMMC / 1 GB RAM — 1–3 light apps; heavy ones (Nextcloud, mail server) not recommended.
- No HW video decode in the headless/minimal image; HDMI console/display works.
- YunoHost keeps an internal test domain `orangepipcplus.local`; ignore its "Portal" link on Windows/other networks and use the IP buttons on the welcome page (or set your own domain).

Built on the Armbian build framework. Author: [imathanasia](https://github.com/imathanasia).
