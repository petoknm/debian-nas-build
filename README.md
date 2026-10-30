# Debian NAS Build for Zyxel Devices

This project builds customized, bootable **Debian 13 (Trixie)** disk images with **OpenMediaVault 8 (Synchrony)** for Zyxel NAS hardware, featuring modern Linux kernels (6.18.x) and native systemd support.

---

## Supported Hardware

- **Zyxel NAS542, NAS540, NAS520** (Mindspeed Comcerto 2000 / LS1024A, ARMv7 Cortex-A9 dual-core)
- **Zyxel NAS326** (Marvell Armada 380, ARMv7 Cortex-A9 dual-core)

---

## Key Features

- **Modern Linux Kernel (6.18.x)**: Replaces the deprecated factory Linux 3.2 kernel while preserving factory recovery partitions.
- **OpenMediaVault 8 (Synchrony)**: Pre-configured with PHP-FPM, Nginx, engine daemon, SaltStack 32-bit runtime, and PAM authentication.
- **Hybrid MBR/GPT Multi-Bay Support**: Employs a Sector 0 DOS MBR (`0x54cdf5da`) and fixed GPT PARTUUID (`54cdf5da-deb1-f007-a694-32880502ef34`), ensuring reliable root mounting even when populated SATA drive bays push the USB stick to `/dev/sde`.
- **Fully Automated First-Boot Kernel Flashing**: Boots via USB, automatically flashes the modern 6.18 kernel to the alternate NAND partition, updates Barebox bootloader parameters, beeps the buzzer, and reboots directly into modern Linux.
- **Dual-Slot NAND Safety**: Dynamically detects whether the NAS is booted from slot 1 or slot 2 and targets the opposite partition, ensuring the stock factory kernel is never overwritten.
- **Hardware Watchdog Disarming**: Disarms MCU and SoC hardware watchdogs during boot and shutdown while disabling systemd runtime watchdog to prevent unwanted reboot loops.
- **Unique First-Boot Security**: Ships zero pre-baked SSH host or user keys and an uninitialized `machine-id`. Generates fresh SSH daemon host keys and root client keypairs automatically on first boot.
- **Native systemd Integration**: Clean hardware management via native systemd units for fan control, LEDs, buttons, and poweroff—no legacy SysV init or opaque archives.
- **Online Rootfs Auto-Expansion**: Convenient `zy-expand-rootfs` utility dynamically expands the root partition to 100% of any USB drive size online with 32-bit ext4 descriptors and synchronous NAND cache flushing.
- **ARM Performance Tuning**: Lowers PHP-FPM process concurrency and tunes frontend polling intervals to optimize responsiveness on low-power dual-core ARM CPUs.
- **Modern OpenSSH**: Full root & admin SSH support with out-of-the-box password and public-key authentication.

---

## Requirements

You can build on any modern Linux distribution using **Podman** or **Docker** (recommended for isolated, reproducible builds).

Required tools on the build host:
- `podman` or `docker` (loop-device access needs `--privileged` and root/sudo privileges)
- `curl` or `wget` (handled automatically by `make` if needed)
- `whiptail` *(optional)*: only required if running interactive `make menuconfig` on the host
- Several GB of free disk space for Debian bootstrap, packages, and images
- A USB flash drive (at least 4GB or 8GB recommended)

The build automatically downloads Zyxel factory firmware from maintained community mirrors (`zyxel.ddnss.eu`) and unpacks it under `fw/`. You do not need to prepare firmware manually.

---

## Quick Start: Building with Make (Recommended)

A compact, modular [`Makefile`](Makefile) orchestrates the entire build pipeline (including prerequisites, kernel download, container execution, and USB flashing):

```bash
git clone https://github.com/petoknm/debian-nas-build.git
cd debian-nas-build

# 1. (Optional) Configure options interactively via Whiptail TUI:
make menuconfig

# 2. Full automated build from scratch (runs stages 01 through 05):
make

# 3. Fast rebuild of just the USB disk image from an existing armhf/ tree (~30 seconds):
make image

# 4. Flash the generated image to a USB flash drive (destroys data on the selected drive):
make flash DISK=/dev/sdX
```

### Makefile Targets:

| Target | Description |
| :--- | :--- |
| `make` *(or `make all`)* | Full automated build from scratch (runs stages 01 through 05) |
| `make menuconfig` | Interactive Whiptail TUI to configure model, OMV, and network |
| `make image` | Fast rebuild of the USB disk image from existing `armhf/` (~30s) |
| `make bootstrap` | Stage 1: Run Debian 13 (Trixie) debootstrap & base packages |
| `make firmware` | Stage 2: Extract Zyxel vendor hardware tools from firmware |
| `make salt-pkg` | Build or fetch standalone 32-bit `salt-minion` deb for armhf |
| `make omv` | Stage 3: Install & configure OpenMediaVault with ARM tuning |
| `make kernel` | Stage 4: Deploy Linux 6.18 BSP and automated NAND boot flashers |
| `make prep` | Download tested Linux 6.18 kernel and verify `.config` |
| `make shell` | Drop into an interactive container `bash` shell |
| `make clean` | Remove temporary build files and generated images |
| `make clean-all` | Clean bootstrapped rootfs, extracted firmware, and images |
| `make clean-salt` | Remove cached standalone `salt-minion` and `php-pam` deb packages |
| `make test` *(or `make verify`)* | Run automated 35-point integrity & security test suite on disk image |
| `make flash DISK=/dev/sdX` | Flash the latest built image to a target USB drive |
| `make help` | Print help and list all targets and variables |

**Customizing Options without TUI**:
```bash
make MODEL=nas540           # Target a different hardware model (nas540, nas520, nas326)
make ENABLE_OMV=false       # Build minimal Debian 13 without OpenMediaVault
make RUNTIME=docker         # Force Docker instead of Podman
```

The generated disk image is saved under `images/`:
```
images/debian-nas-trixie-YY.DDD-armhf.img.zst
```

---

## Repository Architecture

The project maintains a strict separation between build-time tools and runtime NAS components:

- **`scripts/` (Build-Time Host Tools)**:
  Host- and container-side utilities for unpacking factory Zyxel firmware (`zy-fw-extract`, `zy-fw-unpack.py`), extracting vendor hardware control binaries (`zy-fw-get-bin`, `zy-fw-get-lib`), repackaging multi-part kernel images (`repack-zImage.sh`), and building standalone 32-bit SaltStack deb packages (`build-salt-deb.sh`). Modernized for Python 3 and rootless container builds.
- **`packages/` (Cached Host Debian Packages)**:
  Local cache for precompiled or standalone `.deb` packages (such as `salt-minion_*_armhf.deb`).
- **`overlay/` (Runtime NAS Files)**:
  Target root filesystem overlay installed onto the Debian image. Contains native systemd unit definitions (`zy-button.service`, `zy-fan.service`, `zy-hdd-pm.service`, `zy-led.service`, `zy-poweroff.service`, `zy-ready.service`), hardware control scripts, boot files, and Zyxel wrapper binaries. All files are tracked transparently in Git with no opaque binary archive blobs.
- **`armhf/`**:
  The active Debian 13 armhf debootstrap tree. The project strictly preserves Debian merged-usr compatibility (`/lib -> usr/lib`, `/sbin -> usr/sbin`, `/bin -> usr/bin`).

---

## Kernel BSP Packaging & Custom Kernel Builds

`debian-nas-build` consumes a pre-packaged kernel bundle archive:
```
kernel/linux-image-<KERNEL_VER>-nas5xx-armhf.zip
```
By default, the Makefile downloads a tested release bundle from GitHub releases. However, if a matching ZIP file exists locally in `../linux/` (or directly in `kernel/`), `make prep` and `make image` will automatically use your local kernel build instead of downloading.

### Kernel Package Bundle Specification

The kernel ZIP bundle must contain:
1. **`uImage`**: U-Boot legacy kernel image created from `zImage-dtb.ls1024a-nas5xx` (`mkimage` entry/load address `0x0f008000`).
2. **`ls1024a-*.dtb`**: Platform Device Tree Blobs (`ls1024a-nas540.dtb`, `ls1024a-nas520.dtb`, `ls1024a-nas5xx.dtb`, `ls1024a-tsx31.dtb`, `ls1024a-evm.dtb`).
3. **Debian Packages (`.deb`)**:
   - `linux-image-<release>_<pkgver>_armhf.deb`: Kernel modules stripped and installed under `/lib/modules/<release>/`.
   - `linux-headers-<release>_<pkgver>_armhf.deb`: Kernel build headers.
   - `linux-libc-dev_<pkgver>_armhf.deb`: Userland API headers.
   - `firmware-*.deb`: Hardware firmware packages (`firmware-rtl8723d`, `firmware-xr819s`, `firmware-xr829`, `meson-vdec-firmware`).
4. **Maintenance Scripts**: `install-linux.sh`, `install-dtb.sh`, `install-image.sh`, `install-uinitrd.sh`.

### Building a Custom Kernel from `../linux`

To compile and assemble the package bundle expected by this repository:

#### 1. Prerequisites & Toolchain
Ensure the ARM cross-compiler (GCC &ge; 14.1 recommended), U-Boot image tools, and packaging utilities are installed on the host:
```bash
# Debian / Ubuntu:
sudo apt install gcc-arm-linux-gnueabihf u-boot-tools dpkg-dev zip

# Arch Linux:
sudo pacman -S arm-linux-gnueabihf-gcc uboot-tools dpkg zip
```

#### 2. Configure the Kernel
In the `../linux` repository (branch `ls1024a-6.18.60`):
```bash
cd ../linux

# Apply the Comcerto 2000 / LS1024A defconfig
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- ls1024a_defconfig

# Ensure LOCALVERSION matches distro conventions
sed -i 's/^CONFIG_LOCALVERSION=.*/CONFIG_LOCALVERSION="+nas5xx"/' .config
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- olddefconfig
```

#### 3. Compile the Kernel, DTBs, and Modules
```bash
# Compile uImage with appended device tree (LOADADDR=0x0f008000 is required)
make -j$(nproc) ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- \
    LOADADDR=0x0f008000 uImage-dtb.ls1024a-nas5xx dtbs

# Compile kernel modules
make -j$(nproc) ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- modules
```

#### 4. Package the Debian `.deb` Files
```bash
KVER="6.18.60+nas5xx"
PKGVER="6.18.60-20261030-nas5xx"

# Populate Debian package staging directories
make ARCH=arm KERNELRELEASE=$KVER CROSS_COMPILE=arm-linux-gnueabihf- \
    run-command KBUILD_RUN_COMMAND="+scripts/package/builddeb linux-image-${KVER}"

DEB_HOST_GNU_TYPE=arm-linux-gnueabihf make ARCH=arm KERNELRELEASE=$KVER CROSS_COMPILE=arm-linux-gnueabihf- \
    run-command KBUILD_RUN_COMMAND="+scripts/package/builddeb linux-headers-${KVER}"

DEB_HOST_MULTIARCH=arm-linux-gnueabihf make ARCH=arm KERNELRELEASE=$KVER CROSS_COMPILE=arm-linux-gnueabihf- \
    run-command KBUILD_RUN_COMMAND="+scripts/package/builddeb linux-libc-dev"

# Generate DEBIAN/control metadata and build .deb packages using dpkg-deb
for pkg in "linux-image-${KVER}" "linux-headers-${KVER}" "linux-libc-dev"; do
    mkdir -p "debian/$pkg/DEBIAN"
    SIZE=$(du -sk --exclude=DEBIAN "debian/$pkg" | cut -f1)
    cat <<EOF > "debian/$pkg/DEBIAN/control"
Package: $pkg
Source: linux-upstream
Version: $PKGVER
Architecture: armhf
Maintainer: $(git config user.name || id -nu) <$(git config user.email || echo builder@localhost)>
Installed-Size: $SIZE
Section: $([ "$pkg" = "linux-libc-dev" ] && echo devel || echo kernel)
Priority: optional
Homepage: https://www.kernel.org/
Description: Linux kernel package ($pkg) for $KVER
EOF
    (cd "debian/$pkg" && find * -type f ! -path 'DEBIAN/*' -exec md5sum {} + > DEBIAN/md5sums)
    dpkg-deb --root-owner-group --build -Zxz "debian/$pkg" "debian/${pkg}_${PKGVER}_armhf.deb"
done
```

#### 5. Assemble the Release ZIP Bundle
Use an existing release bundle as a template for firmware and helper scripts, then inject the newly built artifacts:
```bash
ZIP_NAME="linux-image-6.18.60-20261030-nas5xx-armhf.zip"
TEMPLATE_ZIP=$(ls -t ../debian-nas-build/kernel/linux-image-*-nas5xx-armhf.zip | head -n1)
TMP_DIR=$(mktemp -d)

# Extract baseline firmware debs and scripts, removing previous kernel debs
unzip -qo "$TEMPLATE_ZIP" -d "$TMP_DIR"
rm -f "$TMP_DIR"/linux-image-*.deb "$TMP_DIR"/linux-headers-*.deb "$TMP_DIR"/linux-libc-dev_*.deb

# Overwrite newly built kernel, DTBs, and Debian packages
cp -p arch/arm/boot/uImage-dtb.ls1024a-nas5xx "$TMP_DIR/uImage"
cp -p arch/arm/boot/dts/nxp/ls/ls1024a-*.dtb "$TMP_DIR/"
cp -p debian/*.deb "$TMP_DIR/"

# Create the bundle in ../linux/ and copy to debian-nas-build
(cd "$TMP_DIR" && zip -r "../$ZIP_NAME" *)
cp -p "../$ZIP_NAME" "../debian-nas-build/kernel/"
rm -rf "$TMP_DIR"
```

#### 6. Rebuild the Distro Image
In `debian-nas-build`:
```bash
cd ../debian-nas-build
make image
```
The Makefile detects `kernel/linux-image-*-nas5xx-armhf.zip`, extracts the new `uImage`, DTBs, and modules, and builds the finalized bootable `.img.zst`.

---

## 32-bit ARM (armhf) SaltStack Support

Starting with SaltStack 3006+ and OpenMediaVault 8, upstream vendors discontinued official precompiled packages for 32-bit architectures (`armhf`, `i386`). Because OpenMediaVault relies on SaltStack for system orchestration and daemon templating (`omv-salt`), 32-bit platforms cannot install OMV directly from upstream Debian repositories.

This build system solves this by building a standalone 32-bit `salt-minion` bundle on the host using `qemu-arm-static`:
- **`scripts/build-salt-deb.sh`**:
  Creates a native 32-bit virtualenv at `/opt/saltstack/salt`, compiles Salt via `pip`, and packages it into `packages/salt-minion_<version>_armhf.deb`.
- **Automatic Caching**:
  The generated `.deb` is saved under `packages/` and reused across builds. Run `make clean-salt` if you want to rebuild it from scratch.
- **Optional Download**:
  If you host the precompiled deb package elsewhere, you can set `SALT_DEB_URL` in `.config` to download it automatically without compiling locally.

---

## Flashing the USB Drive

### Option 1: Direct Flashing via Makefile (Recommended)
`make flash` automatically unmounts target partitions and runs `sgdisk -Z` to zap any leftover partition tables or secondary backup GPT headers from prior expansions before writing:

```bash
make flash DISK=/dev/sdX
```

### Option 2: Manual Flashing with `dd`
When reflashing a USB drive that was previously expanded, always zap the partition structures first so the kernel does not detect a stale secondary GPT header at the end of the physical disk:

```bash
# 1. Unmount and zap old MBR and secondary GPT at the end of the disk
sudo umount /dev/sdX* 2>/dev/null || true
sudo sgdisk -Z /dev/sdX

# 2. Decompress and flash (replace /dev/sdX with your actual USB drive)
zstd -dc images/debian-nas-trixie-*.img.zst | sudo dd of=/dev/sdX bs=4M status=progress conv=fsync
sudo sync
```

> [!IMPORTANT]
> **Troubleshooting: Reflashing Over an Expanded Rootfs ("Ghost Backup GPT" Panic)**
> If you write a new ~2 GB image directly over a previously expanded USB flash drive using plain `dd` without zapping the drive first, `dd` only overwrites the first 2 GB. The stale secondary (backup) GPT header written at the physical end of the 16 GB / 32 GB flash drive remains untouched.
>
> On boot, the Linux kernel detects that the primary GPT header size does not match the physical drive and falls back to the old secondary GPT header at the end of the disk. This creates a partition boundary conflict with the newly written filesystem, resulting in an immediate ext4 mount failure and bootloop:
> ```text
> [   25.820000] EXT4-fs error (device sde2): ext4_get_journal_inode:5814: inode #8: comm swapper/0: iget: bad extra_isize 4419 (inode size 256)
> [   25.840000] EXT4-fs (sde2): no journal found
> [   25.850000] VFS: Cannot open root device "PARTUUID=54cdf5da-deb1-f007-a694-32880502ef34" or unknown-block(8,66): error -117
> [   26.060000] Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(8,66)
> ```
> If you encounter this error after reflashing, simply run `sudo sgdisk -Z /dev/sdX` and reflash the image (or use `make flash DISK=/dev/sdX`, which automates this step).

---

## Automated Image Integrity Test Suite

To ensure image integrity, hardware compatibility, and deployment safety after any code modifications, run the automated test suite:

```bash
make test
# or specify an explicit image:
make test IMG=images/debian-nas-trixie-26.254-armhf.img.zst
```

The test runner (`scripts/test-image-integrity.sh`) executes **35 automated validation checks** directly against the generated distribution image in seconds without requiring root/sudo privileges:

1. **Image Archive & Hybrid Partition Layout (6 checks)**:
   - Validates `zstd` archive checksums and successful decompression.
   - Verifies valid MBR DOS partition table with fixed Disk ID (`0x54cdf5da`).
   - Confirms MBR Partition 1 (`TC_BOOT`, 95 MB, Type `0x0c` W95 FAT32 LBA, Bootable flag active).
   - Confirms MBR Partition 2 (`TC_ROOT`, Type `0x83` Linux).
   - Validates Hybrid GPT table with exact 128-bit PARTUUID (`54cdf5da-deb1-f007-a694-32880502ef34`), ensuring root mounting succeeds on multi-drive NAS configurations where USB becomes `/dev/sde`.
2. **Boot Partition (`TC_BOOT`) Integrity (5 checks)**:
   - Confirms presence and integrity of Linux `uImage` (> 5 MB).
   - Validates Comcerto 2000 Device Tree Blobs (`ls1024a-nas540.dtb`, `ls1024a-nas520.dtb`, `ls1024a-nas5xx.dtb`).
   - Confirms Barebox stock pivot scripts (`debroot.sh`, `usb_key_func.sh`).
   - Confirms stock authentication files (`md5sum`, `nas5xx_check_file`, `salted_md5sum_libzy.so.fw5`).
   - Asserts zero legacy NSA / STG checkfile clutter.
3. **Root Filesystem (`TC_ROOT`) System Configuration & Security (11 checks)**:
   - Checks pure Debian 13 (Trixie) release versioning (`/etc/debian_version`).
   - Verifies `/etc/fstab` persistent `LABEL=TC_ROOT` and `LABEL=TC_BOOT` mounts.
   - **Standard 32-bit ext4 descriptors**: Confirms `^64bit` is set on the filesystem to eliminate `resize_inode` corruption during online expansion on 32-bit ARM.
   - Validates first-boot kernel NAND flasher and expander scripts (`debinit.sh`, `zy-bb-env-and-kernel2-write`, `zy-kernel2-write`, `zy-expand-rootfs`).
   - Verifies dynamic PHP-FPM service detection in `debinit.sh`.
   - Validates vendor controls and MTD flash tools (`info_setenv`, `buzzerc`, `flash_erase`, `nandwrite`).
   - **Kernel & Modules Version Synchronization**: Verifies that the kernel release string embedded in `/boot/uImage` matches the `/usr/lib/modules/<version>` directory on the rootfs, preventing missing network/NAND module panics.
   - **Critical Hardware Drivers**: Confirms presence of `pfe.ko` (Ethernet) and `ls1024a_nand.ko` (NAND flash) within the matching module tree.
   - **Single Kernel Guarantee**: Asserts exactly one kernel module directory exists in `/usr/lib/modules/`, ensuring no orphaned previous kernels remain packaged in the distribution image.
   - **Security**: Asserts zero embedded SSH host keys (`/etc/ssh/ssh_host_*`) or private user keys (`/root/.ssh`), verifying keys are provisioned uniquely on first boot.
   - **Machine Identity**: Asserts uninitialized `/etc/machine-id` (0 bytes) to ensure systemd assigns a unique machine ID on first boot.
4. **OpenMediaVault 8 & SaltStack Runtime (13 checks)**:
   - Validates package installation status (`openmediavault`, `openmediavault-omvextrasorg`).
   - Confirms standalone 32-bit `armhf` packages (`php-pam`, `salt-minion`, `openmediavault-salt`).
   - Checks CLI symlinks (`/usr/bin/salt-call`, `/usr/bin/salt-minion`).
   - Verifies enabled multi-user systemd services (`openmediavault-engined`, `nginx`, `ssh`).
   - Verifies Comcerto 2000 hardware units (`zy-hw-init.service`, `zy-ready.service`, `zy-fanctrl.timer`, `zy-stop.service`).
   - Confirms universal PID 1 compatibility shim (`/etc/preinit` and `/init` symlink).
   - Validates Comcerto PFE network driver configs and persistent link policies.
   - Verifies `/usr/sbin` vendor compatibility symlinks (`setLED`, `buzzerc`, `rtcAccess`, `mrd_mac`).
   - Validates hardware watchdog disarming (`RuntimeWatchdogSec=off` and `OMV_WATCHDOG_ENABLED=NO`).
   - Confirms ARM performance tuning (`pm.max_children = 4`).

---

## First Boot & Automated Kernel Flashing

1. **Insert the USB drive** into any USB port of your powered-off Zyxel NAS.
2. **Turn on the NAS.**
3. **What happens automatically:**
   - The NAS initially boots using the Zyxel stock USB pivot boot mechanism.
   - `debinit.sh` detects that it is running on the temporary factory kernel (3.2.x).
   - It runs `/usr/local/bin/zy-bb-env-and-kernel2-write`:
     - Detects the current NAND boot slot (`curr_bootfrom`).
     - Flashes **Linux 6.18 (`uImage`)** to the alternate NAND partition (`kernel2` or `kernel1`).
     - Updates the Barebox bootloader environment to set `next_bootfrom`.
     - Writes a flash log to `/boot/kernel2_flash.log` on the USB drive.
   - The NAS will **beep the buzzer twice** and automatically **reboot**.
4. **Second Boot (Native Linux 6.18):**
   - Barebox directly boots Linux 6.18 from NAND and mounts the USB drive as root (`/`).
   - The system boots into native Debian 13 with full systemd, networking, and OpenMediaVault 8 services.

---

## Accessing Your NAS

Once the NAS reboots and acquires an IP address via DHCP:

### Web Interface (OpenMediaVault)
- **URL**: `http://<nas-ip>` or `http://nas542.lan`
- **Username**: `admin`
- **Password**: `openmediavault`

### SSH Access
- **Command**: `ssh root@<nas-ip>`
- **Password**: `openmediavault`
- *Note*: You can also log in as `admin` (same password).

---

## Expanding the USB Root Partition (Online)

The flashed image creates a compact ~2 GB root partition so it can be written to almost any USB flash drive. **Auto-expansion runs automatically on first boot** via `debinit.sh` / `zy-expand-rootfs`, safely expanding partition 2 and the ext4 filesystem to 100% of the drive capacity.

If you ever need to re-trigger expansion manually:

### Option 1: Automated zy-expand-rootfs Utility (Recommended)
SSH into the NAS and run the pre-installed expansion utility:
```bash
ssh root@<nas-ip>
zy-expand-rootfs
```
This utility automatically detects your active root block device, relocates the secondary GPT header to the physical end of the disk, expands partition 2 to 100% while preserving the fixed PARTUUID (`54cdf5da-deb1-f007-a694-32880502ef34`), reloads the kernel partition table, resizes ext4 online, and synchronously commits descriptors to NAND flash.

### Option 2: Manual Expansion via sgdisk
If you prefer running the commands manually:
```bash
ssh root@<nas-ip>

# (Assuming the USB drive is /dev/sde - verify with lsblk first)
sgdisk -e /dev/sde
sgdisk -d 2 -n 2:0:0 -c 2:TC_ROOT -t 2:8300 -u 2:54cdf5da-deb1-f007-a694-32880502ef34 /dev/sde
partx -u /dev/sde
resize2fs /dev/sde2
sync
```

Verify the expanded filesystem:
```bash
df -h /
```

---

## Setting Up Storage & Existing RAID Arrays

### Importing an Existing mdadm RAID Array

If your NAS already has hard drives with an existing Linux software RAID (RAID 1, 5, or 6):

1. SSH into the NAS as root:
   ```bash
   ssh root@nas542.lan
   ```
2. Scan and assemble existing arrays:
   ```bash
   mdadm --assemble --scan
   ```
3. Save the array configuration to `/etc/mdadm/mdadm.conf`:
   ```bash
   /usr/share/mdadm/mkconf > /etc/mdadm/mdadm.conf
   update-initramfs -u
   ```
4. In the OpenMediaVault WebGUI, go to **Storage ➔ File Systems ➔ Mount Existing** to mount your data filesystems and set up shared folders.

---

## Performance Tips for Low-Power Dual-Core ARM

To get the smoothest performance out of the LS1024A / Cortex-A9 hardware:

1. **Dashboard Widgets**: In the OMV WebGUI, click the **Settings (gear/sliders)** icon at the top right of the **Dashboard**. Disable heavy, high-frequency widgets like *CPU graphs*, *RRD graphs*, and *Memory*. Keep only *System Information* and *File Systems*.
2. **PHP-FPM Pool**: Already tuned to `pm.max_children = 4` in `/etc/php/*/fpm/pool.d/openmediavault-webgui.conf` (PHP 8.4) to avoid CPU context-switching starvation.
3. **Frontend Polling**: The frontend background task polling interval is pre-set to 2500ms (every 2.5s instead of 0.5s).

### Network Transfer Tuning (NFS vs SMB)

On low-power dual-core ARM CPUs, CPU crypto/signing overhead can bottleneck network transfers:

* **NFS (Recommended for Linux clients)**:
  * Delivers **~65 MB/s reads** out of the box (nearly double SMB throughput).
  * In OMV (**Services ➔ NFS ➔ Shares ➔ Edit**), set **Extra options** to `async` for full ~55–60 MB/s sequential write performance.
* **Samba / SMB**:
  * Default modern SMB3 packet signing limits write speeds to ~28 MB/s due to CPU hashing.
  * To double SMB write speed to ~55 MB/s, add `server signing = no` to `/etc/samba/smb.conf` under `[global]` and restart Samba (`systemctl restart smbd`).

---

## Safety & Rollback

The stock factory kernel remains safe in NAND slot 1. If you ever need to restore the NAS to stock firmware:

1. Unplug the USB drive and reboot the NAS, **OR**
2. SSH into the NAS and set the boot slot back to stock:
   ```bash
   /firmware/sbin/info_setenv next_bootfrom 1
   reboot
   ```

---

## License

This project is licensed under the GPL-2.0 / MIT licenses compatible with Debian and upstream OpenMediaVault distributions.
