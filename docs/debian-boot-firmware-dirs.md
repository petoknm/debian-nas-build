# Boot and Firmware Directory Architecture

## 1. Overview & Problem Statement

On the Zyxel NAS5xx series (and many embedded ARM systems), the primary bootloader (**Barebox**) boots from the external USB drive by reading from the first partition (`TC_BOOT`), which is formatted as **FAT32 (VFAT)**. This partition holds Barebox environment scripts, device tree binaries (`.dtb`), and the kernel image (`uImage`).

In `debian-nas-build`, this FAT32 partition has historically been mounted directly at `/boot`:
```text
LABEL=TC_BOOT /boot vfat defaults,noatime 0 0
```

While this works for simple static file storage, it introduces fundamental incompatibilities with the Debian package manager (`dpkg`) when installing or upgrading kernel packages (`linux-image-*.deb`).

---

## 2. Technical Mechanics of the `dpkg` Failure

Standard Debian kernel packages install kernel artifacts directly into `/boot/`:
- `/boot/vmlinuz-<version>`
- `/boot/System.map-<version>`
- `/boot/config-<version>`

When running `dpkg -i linux-image-*.deb` to upgrade or reinstall an existing kernel, `dpkg` encounters two strict limitations of the FAT filesystem:

### A. Lack of Hardlink Support (`link(2)`)
When `dpkg` upgrades a package (`src/main/archives.c`), it ensures atomic rollback safety by creating a backup hardlink of any existing file before overwriting it:
```c
link("/boot/System.map-...", "/boot/System.map-...dpkg-tmp")
```
- On Unix filesystems (`ext4`, `btrfs`, `xfs`), this is an atomic, constant-time operation.
- **FAT filesystems do not support hardlinks**. The Linux kernel `vfat` driver returns `-EPERM` (`Operation not permitted`).
- Consequently, `dpkg` immediately aborts the installation:
  ```text
  dpkg: error processing archive linux-image-...deb (--install):
   unable to make backup link of './boot/System.map-...' before installing new version: Operation not permitted
  ```

### B. Lack of POSIX Ownership (`chown(2)`)
If `.deb` packages are assembled on a developer workstation without `--root-owner-group`, the archive retains the host user's UID/GID (e.g. `1000:1001`). When `dpkg` extracts the archive on the target system, it attempts to `chown` the files to `1000:1001`. On a VFAT filesystem mounted without UID mapping, this call also returns `-EPERM`.

---

## 3. The Modern Debian Standard: `/boot/firmware` (Target Architecture)

In Debian 11 (Bullseye), Debian 12 (Bookworm), and Debian 13 (Trixie), the Debian ARM team and Raspberry Pi OS resolved this architecture cleanly by separating POSIX `/boot` from the FAT firmware partition:

1. **`/boot` lives on the native root filesystem (`ext4`)**:
   - `/boot` is part of the `ext4` root partition.
   - `dpkg -i linux-image-*.deb` unpacks into `/boot` natively. Hardlinks, symlinks (`vmlinuz -> ...`), atomic replacements, and file permissions work out of the box with zero workarounds.
   - `update-initramfs` builds `/boot/initrd.img-...` on ext4.

2. **The FAT partition is mounted at `/boot/firmware`**:
   ```text
   LABEL=TC_BOOT /boot/firmware vfat defaults,noatime,quiet 0 0
   ```
   - Only firmware and bootloader-consumed files reside on this partition: `uImage`, `*.dtb`, `barebox/`, `debroot.sh`.

3. **Kernel post-install hook synchronizes boot files**:
   - Debian provides standard hook directories `/etc/kernel/postinst.d/` and `/etc/kernel/postrm.d/`.
   - A hook script (`/etc/kernel/postinst.d/zz-zy-boot`) automatically copies the generated `uImage`, `.dtb`, and `initrd` into `/boot/firmware/` and/or updates NAND slot 2.
   - Symlinks or compatibility aliases (e.g. `/boot/uImage -> /boot/firmware/uImage`) ensure legacy scripts continue to find their expected paths.

---

## 4. Current Decision: Transitional Solution via Dpkg Hooks

### Rationale
Migrating the live mountpoint from `/boot` to `/boot/firmware` on an existing, running embedded system carries operational risk:
- Multiple preinit and systemd scripts (`debinit.sh`, `zy-kernel2-write`, `zy-expand-rootfs`, `zy-boot-debug`) reference `/boot/uImage` and `/boot/` directly.
- The Barebox boot environment and early init scripts rely on predictable partition layouts.

To avoid regression risk on the live deployment while still enabling full, native package management via `dpkg -i`, we adopt **Option 2** as a transitional measure.

### Implementation Details
The transitional solution retains `TC_BOOT` mounted at `/boot`, but integrates clean userland hooks in `debian-nas-build`:

1. **Package Owner Normalization**:
   Kernel packages built by `debian-nas-build` must always be packaged with `dpkg-deb --root-owner-group` to ensure files are owned by `root:root` (0:0).

2. **Mount Option Normalization**:
   The `/boot` entry in `/etc/fstab` and `debinit.sh` includes the `quiet` mount option (`defaults,noatime,quiet`). This suppresses `EPERM` on `chown`/`chmod` calls on VFAT.

3. **Dpkg Invoke Hook (`/etc/dpkg/dpkg.cfg.d/zy-boot`)**:
   A dpkg hook script executes around package management invocations:
   - **`DPkg::Pre-Invoke`**: Detects if `/boot` is a mounted VFAT filesystem and temporary link-safe handling is required during package extraction.
   - **`DPkg::Post-Invoke`**: Ensures `uImage`, DTBs, and configuration files are properly synchronized to the boot partition after kernel packages are installed or upgraded.

### Roadmap to Full `/boot/firmware` Transition
When a clean window is available for a full rootfs image re-flash:
1. Update `Makefile` to mount `TC_BOOT` at `mnt_tmp/boot/firmware` in `/etc/fstab`.
2. Update `debinit.sh` and helper scripts (`zy-expand-rootfs`, `zy-kernel2-write`) to reference `/boot/firmware`.
3. Add `/etc/kernel/postinst.d/zz-zy-boot` to automate `uImage` and DTB synchronization to `/boot/firmware/`.
4. Transition `/boot` entirely to the native `ext4` root filesystem.
