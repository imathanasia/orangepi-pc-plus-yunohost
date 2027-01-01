![Orange Pi PC Plus — Debian 13 + YunoHost 13](hero.png)

# Orange Pi PC Plus — Turnkey Self-Hosted Linux

**Ready-to-flash image** for the Xunlong Orange Pi PC Plus (Allwinner H3, 1 GB RAM, 8 GB eMMC). Debian 13 trixie, a 7.4 edge kernel, Crust SCP deep suspend, working single-phy Wi-Fi, and **YunoHost 13 pre-installed** (668 native apps). Download → unpack → flash → boot. No installations, no setup marathons.

## Why this is different from every other PC Plus image
- **Newest kernel available for this board**: published PC Plus images stop at 6.18 LTS; this ships **7.4.0-edge-sunxi** — the newest mainline tree with the full Armbian patch series.
- **Crust SCP deep suspend that actually resumes**: U-Boot 2026.10 embeds Crust v0.6.10000 SCP firmware with `CONFIG_SUN6I_MSGBOX=y`, PSCIv1.1, `s2idle [deep]` and `rtcwake`. Wi-Fi stays powered across suspend; most images for this H3 board have no working deep sleep.
- **One real Wi-Fi radio**: RTL8189FTV SDIO driver rebuilt without `CONFIG_CONCURRENT_MODE`, so the phantom second `wlan1` phy is gone — just `phy#0 / wlan0`.
- **Board-specific thermal policy**: passive trips at 60/70/85 °C (critical 105 °C) with cpufreq cooling, replacing the stock 75/80/85/90/95 °C table.
- **Native app store, no Docker tax**: YunoHost 13.0.12 installed with its 668-app catalog and mail stack trimmed. Compare with CasaOS/DietPi/OpenWrt routes that either need Docker (~680 MB idle on 1 GB RAM), lack an official PC Plus image, or have no driver for the built-in Wi-Fi. Apps install natively from the web admin — no containers.
- **Works on any DHCP network**: DSM-styled quick-start page at `http://<DHCP-IP>/` with buttons to YunoHost Admin and User Portal that resolve by IP (no `.local` needed). `opi-help` lists easy CLI tools: `opi-wifi`, `opi-emmc`, `opi-apps`, `opi-net`, `opi-suspend`, `opi-status`, `opi-diag`, `opi-config-export`.
- **Live MOTD**: CPU temp, frequency/governor, memory, zram swap, disk, failed units, Wi-Fi, suspend state + `Author: imathanasia — https://github.com/imathanasia`.

## How to flash (Windows first)
Download `orange-pi-pc-plus-yunohost-v1.0.img.xz` from **Releases** and unpack it to get the `.img` (or let the tool read `.xz` directly).

**Windows (recommended, no commands):**
1. **Balena Etcher** — select the `.img.xz`, select your microSD (≥8 GB), Flash.
2. **Rufus** — select the unpacked `.img`, choose **DD Image** mode, select your microSD, Start.
3. **Alex Page USB Image Tool** — [download](https://www.alexpage.de/usb-image-tool/download/), run as admin, Restore the `.img` to your microSD.

**Linux / macOS:**
```bash
xz -dc orange-pi-pc-plus-yunohost-v1.0.img.xz | sudo dd of=/dev/sdX bs=4M status=progress conv=fsync
```
Replace `/dev/sdX` with your microSD device (check `lsblk`). Do **not** use `armbian-install`.

**Installing to internal eMMC** (from a booted SD or another Linux system on the board): `opi-emmc orange-pi-pc-plus-yunohost-v1.0.img.xz` — plain `dd` to `/dev/mmcblk2` with a unique rootfs UUID. **Never** write to `/dev/mmcblk1` — that is the SDIO Wi-Fi, not eMMC. The root partition auto-expands on first boot to fill the card or eMMC.

## First boot
1. Insert the flashed microSD (or boot eMMC), power on, wait ~1 minute.
2. Find the board's DHCP IP in your router's client list.
3. Open `http://<IP>/` in a browser — the quick-start page links to YunoHost Admin and the User Portal.

**Defaults** (change after first login):
- SSH: `root` / `orangepi`
- YunoHost web admin: `opiadmin` / `orangepi` at `https://<IP>/yunohost/admin`
- Hostname `orangepipcplus`, DHCP on all networks.

Run `opi-help` in SSH for all included commands.

## Known limitations
- 100 Mbps Ethernet only (H3 hardware limit); no Bluetooth on this board.
- Onboard PCB Wi-Fi antenna has short range (stronger AP or external antenna helps).
- 7.3 GiB eMMC / 1 GB RAM — suited to 1–3 light apps; heavy ones (Nextcloud, mail server) not recommended.
- No hardware video decode in this headless image; HDMI console/display at 1920x1080p60 works.
- YunoHost keeps an internal local test domain; ignore its "Portal" link and use the IP buttons on the quick-start page, or set your own real domain under Domains in YunoHost.

Built on the Armbian build framework. Author: [imathanasia](https://github.com/imathanasia).
