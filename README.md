## Support

Need help, have questions, or want to chat with other users? Join the Discord:

[![Discord](https://img.shields.io/badge/Discord-Join%20Us-5865F2?logo=discord&logoColor=white)](https://discord.com/invite/ZwHAVHUsFR)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/sicxnull)

# Bobcat 300 Miner – Armbian Build
**Version:** v26.02 rolling  
**Hardware:** Bobcat 300 (RK3566)  
**Kernel:** Linux 6.18.4-current-rockchip64  
 
---
 
## Overview
Custom **Armbian** image for the **Bobcat 300 Miner** running on **Rockchip RK3566** hardware.
 
⚠️ **Important:** Boot behavior differs by model.  
Please read the correct section below for your device.
 
🛑 **Before you run `apt upgrade` / `apt full-upgrade`:** these images use their own kernel, DTB and U-Boot packages, and a free kernel/U-Boot upgrade can break your boot. Jump to **[Upgrade Safety](#upgrade-safety--holding-kernelu-boot-packages)** and hold those packages first — do this right after your first successful boot, before you forget.
 
---
 
## Supported Models & Downloads
- **Bobcat 300 G280 (SD Boot Version- NO WIFI)**
  
  https://github.com/sicXnull/Bobcat-Armbian/releases/download/1.0/BobcatArmbian280.img.xz
- **Bobcat 300 G285 (SD Boot Version)**  
  https://github.com/sicXnull/Bobcat-Armbian/releases/download/1.0/BobcatArmbian285.img.xz  
- **Bobcat 300 G290 (eMMC Flasher)**  
  [https://github.com/sicXnull/Bobcat-Armbian/releases/download/1.0/Bobcat29X_EMMC_Flasher.img](https://github.com/sicXnull/Bobcat-Armbian/releases/download/1.0/Bobcat29X_EMMC_Flasher.img.xz)  
- **Bobcat 300 G295 (eMMC Flasher)**  
  [https://github.com/sicXnull/Bobcat-Armbian/releases/download/1.0/Bobcat29X_EMMC_Flasher.img](https://github.com/sicXnull/Bobcat-Armbian/releases/download/1.0/Bobcat29X_EMMC_Flasher.img.xz) 
---
 
# G280/285 – SD Card Boot (No eMMC Flash Required)
The **G280 / G285 boots and runs entirely from the SD card.**  
Nothing is written to internal eMMC.
 
---
 
## Installation (G280/285)
 
### 1️⃣ Flash the Image to SD Card
 
### Linux
```bash
xz -d BobcatArmbian285.img.xz
sudo dd if=BobcatArmbian285.img of=/dev/sdX bs=4M status=progress conv=fsync
sync
```
 
### macOS
```bash
xz -d BobcatArmbian285.img.xz
diskutil list
diskutil unmountDisk /dev/diskX
sudo dd if=BobcatArmbian285.img of=/dev/rdiskX bs=4m
diskutil eject /dev/diskX
```
 
### Windows
Use **Balena Etcher**:
1. Select `BobcatArmbian285.img.xz`  
2. Select your SD card  
3. Click **Flash**
---
 
### 2️⃣ Boot Device
1. Power off the Bobcat  
2. Insert SD card  
3. Power on device  
4. System will boot directly from SD card  
✔ No eMMC flashing  
✔ No waiting process  
✔ Safe & reversible (remove SD to restore stock)
 
---
 
# G290 / G295 – eMMC Flasher Image
The **G290 and G295 use a flasher image**.  
This image boots from SD and automatically flashes Armbian to internal eMMC.
 
⚠️ This will overwrite the internal OS.
 
---
 
## Installation (G290 / G295)
 
### 1️⃣ Burn Image to SD Card
Flash:
```
Bobcat29X_EMMC_Flasher.img
```
Use:
- Linux `dd`
- macOS `dd`
- Windows (Balena Etcher)
---
 
### 2️⃣ Flash eMMC
1. Power off the Bobcat  
2. Insert SD card  
3. Power on the device  
4. The device will automatically begin flashing eMMC  
5. **Wait up to 10 minutes**  
6. The LED will begin flashing when complete  
⚠️ Do **NOT** power off during flashing
 
---
 
### 3️⃣ After Flash Completes
1. Power off the device  
2. Remove SD card  
3. Power on again  
4. System now boots from internal eMMC  
---
 
# First Boot
**Default Login:**
```
Username: root
Password: 1234
```
 
You will be prompted to:
- Change root password  
- Create a new user  
🛑 **Next step:** before you run any `apt upgrade`, go hold the kernel/U-Boot packages — see **[Upgrade Safety](#upgrade-safety--holding-kernelu-boot-packages)** below.
 
---
 
# Helium Installation (Only for 285/29x)
```bash
wget https://raw.githubusercontent.com/sicXnull/Bobcat-Armbian/refs/heads/main/install_helium.sh
chmod +x install_helium.sh
./install_helium.sh
```
 
---
 
# Upgrade Safety — Holding Kernel/U-Boot Packages
These images use a kernel, DTB and U-Boot built for the Bobcat, but they are subscribed to the stock Armbian package repository. Letting `apt` freely upgrade the kernel, DTB, U-Boot or board support packages can break boot. For those reading this later:
 
1. Once you get a good Armbian boot and want to make it safe to `sudo apt upgrade`, do this:
```bash
sudo apt-mark hold linux-image-current-rockchip64 linux-dtb-current-rockchip64 linux-u-boot-bobcat-29x-current armbian-bsp-cli-bobcat-29x-current
```
 
This holds the kernel, DTB, U-Boot and board support packages back. `apt` honors holds for both `sudo apt upgrade` and `sudo apt full-upgrade`; the held packages show up as "kept back". Check what is held with `apt-mark showhold`. The same command applies to the G285 image: its packages also use the `bobcat-29x` names.
 
## Upstream Armbian status (December 2026)
 
- **G290 / G295 (Bobcat 29X):** now a community-supported board in upstream Armbian ([armbian/build#11177](https://github.com/armbian/build/pull/11177), merged 2026-11-18). The stable repository ships `rk3566-bobcat-29x.dtb` in `linux-dtb-current-rockchip64` as of 26.11.6 (kernel 6.18.67). Upgrading an existing install of this image to the stock packages has **not been tested yet**, so keep the hold until someone confirms it boots.
- **G285 (Bobcat 285):** upstream support is in review ([armbian/build#11814](https://github.com/armbian/build/pull/11814)). Keep the hold on this image **even after that merges**: the SD image here boots `dtb/rockchip/rk3566-bobcat.dtb` with `root=/dev/mmcblk0p3`, and the stock DTB package will ship the board as `rk3566-bobcat-285.dtb`, so a stock kernel/DTB upgrade leaves this image without its device tree.
- **G280:** no upstream work yet.
 
---
 
## Notes
- G280 / G285 → Runs fully from SD card  
- G290 / G295 → SD card flashes eMMC  
- First boot may take several minutes  
- See **Upgrade Safety** above before running `apt upgrade`/`apt full-upgrade`
---
 
