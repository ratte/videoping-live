videoping live
==============

A bootable live Linux image (USB stick or DVD) that starts
[videoping](https://github.com/toastbrotch/videoping) automatically: plug in the stick,
boot, play. Nothing is installed on the machine's disk.

- **Debian 13 "trixie"**, built with Debian's official [live-build](https://live-team.pages.debian.net/live-manual/)
- boots on BIOS and UEFI machines (hybrid ISO, can be written to a USB stick as it is). The
  boot menu starts the live system after 3 seconds, so no keyboard is needed
- logs in automatically and starts **videoping full screen**. If videoping quits or crashes,
  it starts again within a few seconds
- **audio for VJing**: PipeWire with PulseAudio, ALSA and **JACK** clients, realtime
  scheduling (rtkit plus limits for the `audio` group), and the kernel booted with
  `threadirqs preempt=full`. USB autosuspend is off, so audio interfaces and MIDI controllers
  don't drop out. Optional PREEMPT_RT kernel
- **USB audio interfaces**: every class-compliant interface works through the kernel's
  `snd-usb-audio` driver. The image also has the firmware loaders for older devices that need
  them, the ALSA UCM profiles, `alsa-scarlett-gui` for Focusrite Scarlett / Clarett mixers,
  `pavucontrol` (mixer) and `qpwgraph` (audio and MIDI patchbay). PipeWire follows the sample
  rate of the device (44.1, 48, 88.2 or 96 kHz)
- **video**: Mesa OpenGL for Intel, AMD and NVIDIA (nouveau), VA-API hardware decoding,
  the full GStreamer plugin set, and the GPU firmware
- **NVIDIA**: the proprietary NVIDIA driver with two boot menu entries of its own, also for
  hybrid laptops (Intel / AMD + NVIDIA), see [NVIDIA](#nvidia-and-hybrid-laptops)
- **MIDI**: ALSA, class-compliant USB MIDI controllers need no driver
- **network**: NetworkManager (internet for videopong.net and the AI tab), Avahi / mDNS for NDI
  discovery
- **clips on a USB stick**: sticks and disks are mounted automatically under `/media/vj/<label>`.
  exFAT, FAT, NTFS and ext4 all work
- screens: every connected screen is switched on, side by side from left to right. The first
  one shows the videoping ui, and the output goes to whichever screen you choose in videoping

Not included: the NDI runtime (`libndi.so.6`, proprietary license). It can be installed on the
running live system, see below.

## preparing the live system

Download `videoping-live-<version>-amd64.iso` from the
[releases](https://github.com/ratte/videoping-live/releases) and write it to a USB stick of at
least 2 GB. **All data on the stick is lost.**

**With balenaEtcher** (Windows, macOS, Linux; the easiest way):

1. Install [balenaEtcher](https://etcher.balena.io/) and start it
2. *Flash from file*: choose the downloaded `.iso`
3. *Select target*: choose the USB stick. Check that it is really the stick and not a disk
4. *Flash!* Etcher writes the image and then checks it (*Validating*). Wait until it says
   *Flash Complete!*

If Etcher warns that the image is not a bootable "hybrid" image or has no partition table, go on:
the ISO is a hybrid image and boots from a USB stick as it is. Afterwards Windows may say the
stick needs formatting: don't format it, that is normal for a Linux stick.

**On Linux without Etcher**: `sudo dd if=videoping-live-….iso of=/dev/sdX bs=4M conv=fsync
status=progress` (`/dev/sdX` is the whole stick, not a partition; check with `lsblk`).

## booting the live system

Then boot from the stick: plug it in, switch the machine on and pick the USB stick in the boot
menu (often F12, F11, F8 or Esc while starting). The live system needs an
x86-64 (amd64) machine; Macs with Apple silicon can't boot it. If the stick doesn't show up,
turn off *Secure Boot* in the firmware settings.

| keys | |
|---|---|
| right click on the desktop, or **Ctrl+Alt+M** | menu: restart videoping, screens, audio, network, terminal, log, reboot, power off |
| **Ctrl+Alt+R** | restart videoping |
| **Ctrl+Alt+S** | arrange the screens again (after plugging in a projector) |
| **Ctrl+Alt+A** | audio mixer (pavucontrol) |
| **Ctrl+Alt+P** | audio / MIDI patchbay (qpwgraph) |
| **Ctrl+Alt+T** | terminal |
| **Ctrl+Alt+F2** … **F6** | text consoles; **Ctrl+Alt+F1** goes back |

- **NDI**: menu → *Install NDI runtime* (or `videoping-install-ndi` in a terminal). It takes
  `Install_NDI_SDK_v6_Linux.tar.gz` from a USB stick if one has it (works offline), otherwise
  downloads it from ndi.tv, runs Vizrt's installer (read and accept the NDI license with `y`)
  and copies `libndi.so*` to `~/.local/lib`, following videoping's `install.md`. Like everything
  else it is gone after a reboot, unless you use persistence
- user `vj`, password `live`, `sudo` without a password
- logs: `journalctl -b -t videoping-live -t videoping`. `videoping-live` lists the GPU, audio
  cards, audio inputs and outputs and the MIDI devices found at startup
- debugging: add `videoping.noautostart` to the kernel command line (press `e` / `Tab` in the
  boot menu) to get a plain console on tty1 instead of the session
- keyboard layout `ch`, time zone `Europe/Zurich`, English ui. Change them in `live/bootappend`
  (`keyboard-layouts=de`, `us`, … / `timezone=…`) or at boot in the boot menu

**Nothing is saved**: the live system starts fresh on every boot (videoping settings, MIDI
mappings, the AI key). Keep clips and sessions on a USB stick, or set up live-boot
[persistence](https://live-team.pages.debian.net/live-manual/html/live-manual/customizing-run-time-behaviours.en.html#persistence)
(a partition labelled `persistence` with a `persistence.conf` containing `/home union`, and
`persistence` added to the kernel command line).

## NVIDIA and hybrid laptops

The normal boot entry (*Live system*, starts by itself after 3 seconds) uses the free driver
(nouveau / Mesa) on NVIDIA cards, and the Intel / AMD GPU on hybrid laptops. For the proprietary
NVIDIA driver, pick one of these in the boot menu (arrow keys, or the hotkey):

| boot menu entry | key | |
|---|---|---|
| *NVIDIA driver: hybrid laptop* | **n** | the desktop runs on the Intel / AMD GPU, videoping renders on the NVIDIA GPU (PRIME render offload, `videoping --nvidia`). What the [videoping manual](https://github.com/toastbrotch/videoping/blob/main/install.md#4-run-on-the-discrete-nvidia-card-hybrid-laptops) describes in section 4 |
| *NVIDIA driver: everything on the NVIDIA GPU* | **g** | the whole desktop runs on the NVIDIA GPU, like `system76-power graphics nvidia`. For gigs where the projector is connected to a port wired to the NVIDIA GPU, and for desktop PCs with an NVIDIA card |

- videoping shows the GPU it uses in the output options (`gpu: NVIDIA GeForce ...`)
- in both modes the screens on the ports of either GPU are switched on. A screen wired to the
  other GPU than the one that renders gets every frame copied, so connect the projector to the
  rendering GPU if there is a choice
- recording (REC) can use NVENC
- driver 550 (Debian 13): GeForce GTX 750 / 900 (Maxwell) up to RTX 40. **Not** RTX 50 and not
  older cards
- if the driver can't be used (no NVIDIA GPU, one it doesn't support, or *Secure Boot* is on: the
  kernel modules are not signed), the system goes on with the free driver. See
  `journalctl -b -t videoping-live -g gpu`
- if the screen stays black in one of these modes, reboot into the normal entry
- to make one of them the default, build the image with
  `VP_BOOTAPPEND_EXTRA="videoping.gpu=hybrid modprobe.blacklist=nouveau"`
- the PREEMPT_RT image (`VP_KERNEL=rt-amd64`) has no NVIDIA driver, Debian's doesn't support it

## build and test with Vagrant

Requirements on the host: VirtualBox 7 and Vagrant 2.4 (tested: VirtualBox 7.2.22,
Vagrant 2.4.9), about 30 GB free disk. Building takes 30 to 60 minutes the first time.

```sh
vagrant up
```

This starts a Debian 13 build VM (`bento/debian-13`) and runs, as Vagrant provisioners:

| step | | result |
|---|---|---|
| `packages` | live-build, QEMU, videoping build dependencies | |
| `rust` | Rust via rustup | |
| `deb` | builds the videoping `.deb` on Debian 13 (`scripts/build-videoping-deb.sh`) | `debs/videoping_*.deb` |
| `iso` | builds the live ISO (`scripts/build-iso.sh`) | `out/videoping-live-<date>-amd64.iso` |
| `smoke` | boots the ISO headless in QEMU, checks on the serial console that videoping runs and that the screen is not one flat colour (`scripts/smoke-test.sh`) | `out/smoke-test/serial.log`, `screen.png` |

The build VM has nested virtualization turned off: with VirtualBox 7.2, KVM inside the VM
corrupted the test system's memory and then crashed the build VM. The smoke test therefore uses
QEMU's software emulation. That is slow (about 5 minutes) but reliable.

Rebuild after a change:

```sh
vagrant provision --provision-with iso,smoke            # image only
VP_REBUILD_DEB=1 vagrant provision --provision-with deb,iso,smoke   # new videoping too
```

Test it by hand in a VirtualBox window, on the host (two screens, sound, USB pass-through):

```sh
scripts/run-virtualbox.sh               # boots out/videoping-live-latest.iso
VP_FIRMWARE=efi scripts/run-virtualbox.sh   # the same, UEFI boot
scripts/run-virtualbox.sh --delete      # remove the test VM
```

`VP_VBOX_UI=headless` starts it without a window (take screenshots with
`VBoxManage controlvm videoping-live-test screenshotpng shot.png`). Other settings: `VP_MONITORS`
(default 2), `VP_3D`, `VP_MEMORY`.

To test a USB audio interface or MIDI controller in the test VM, select it in the VM window
under *Devices → USB* (VirtualBox needs the Extension Pack for USB 3, and your host user in the
`vboxusers` group).

VirtualBox and QEMU only emulate the GPU (no hardware video decoding, slow 3D), so check
performance on real hardware.

### settings

Environment variables for `vagrant up` / `vagrant provision`:

| variable | default | |
|---|---|---|
| `VP_SRC` | `../videoping` if it exists | videoping source folder on the host (the working tree as it is, uncommitted changes included). Without it: a git clone of `VP_REPO`. Changing it needs `vagrant reload` |
| `VP_REPO` | `https://github.com/toastbrotch/videoping.git` | videoping repository |
| `VP_REF` | `main` | branch or tag |
| `VP_REBUILD_DEB` | unset | `1`: build a new `.deb` even if `debs/` has one |
| `VP_KERNEL` | `amd64` | `rt-amd64`: Debian's PREEMPT_RT kernel |
| `VP_BOOTAPPEND_EXTRA` | unset | extra kernel parameters |
| `VP_SMOKE_ACCEL` | `auto` | smoke test: `kvm` or `tcg` (software emulation) |
| `VP_SMOKE_APPEND` | unset | smoke test: extra kernel parameters, e.g. `videoping.gpu=hybrid modprobe.blacklist=nouveau` (tests the fallback without an NVIDIA GPU) |
| `VP_SMOKE_TIMEOUT` | 300 s (KVM), 1500 s (tcg) | smoke test: how long to wait for videoping |
| `VP_BOX`, `VP_CPUS`, `VP_MEMORY` | `bento/debian-13`, `4`, `8192` | build VM |

A ready-made videoping `.deb` can also be put into `debs/`. Every `.deb` there goes into the
image. It must work on Debian 13 (packages built on Ubuntu 24.04 usually do).

### without Vagrant

On a Debian 13 machine, as root:

```sh
apt install live-build
scripts/build-videoping-deb.sh   # as a normal user with Rust; or put a .deb into debs/
sudo scripts/build-iso.sh
scripts/smoke-test.sh            # needs qemu-system-x86, xorriso, socat, netpbm
```

Or everything in one go, in a container (what GitHub Actions runs):

```sh
docker run --rm --privileged --device /dev/kvm -v "$PWD:/src" -w /src \
  -e VP_REF=main debian:trixie scripts/ci-build.sh
```

## build on GitHub (releases)

`.github/workflows/build-iso.yml` builds the image on GitHub Actions with `scripts/ci-build.sh` in
a privileged `debian:trixie` container: the videoping `.deb` from source (`toastbrotch/videoping`,
branch `main` by default), the ISO, and the smoke test in QEMU with KVM. It takes about 40 minutes.

- **automatic**: `.github/workflows/follow-videoping.yml` checks videoping's releases every hour.
  When videoping publishes a new release `v*` (e.g. `v0.0.3`), it builds the image with that
  videoping version and publishes it here as release `v0.0.3`, so the release numbers are the
  same. It never builds a version older than one already released here; drafts are picked up
  once published. *Run workflow* on it checks right away, or builds a given videoping tag.
  GitHub turns scheduled workflows off after 60 days without activity in the repository; turn
  it on again under Actions → *follow-videoping*
- **release by hand**: push a tag, e.g. `git tag v0.0.3 && git push origin v0.0.3`. videoping is
  built from its tag of the same name if it has one, else from `main`. The release gets
  `videoping-live-0.0.3-amd64.iso`, its `.sha256` and the package list, and the release notes
  say which videoping commit is inside
- **by hand**: Actions → *build-iso* → *Run workflow*, with the videoping branch or tag, the
  kernel (`amd64` / `rt-amd64`) and optionally a release tag. Without a release tag the ISO is
  kept as a workflow artifact for 7 days
- every run keeps the smoke test's serial log and screenshot as the artifact `smoke-test`

The NDI runtime is never part of the release (see `videoping-install-ndi`). GitHub allows 2 GiB
per release file; the ISO is about 1.5 GB.

## tested

On 2026-11-27, on a Linux host with VirtualBox 7.2.22, Vagrant 2.4.9, box `bento/debian-13`
v202510.26.0, videoping 0.1.0 (723b0d9 plus local changes):

- the first `vagrant up` took about 50 minutes: build tools 5 min, videoping `.deb` 10 min,
  ISO 20 min (1.4 GB), smoke test 5 min. A rebuild of the ISO alone takes about 10 minutes
- smoke test (QEMU, software emulation): `smoke-test: OK`. The log shows kernel 6.12 with
  `preempt=full`, Mesa 25.0 llvmpipe with OpenGL 4.5, `PulseAudio (on PipeWire 1.4.2)` with
  the emulated Intel HDA card as sink and source, and videoping running
- VirtualBox, BIOS and UEFI: the boot menu times out after 3 s, and videoping comes up full
  screen without a window frame (60 fps in the BIOS VM)
- NVIDIA driver (2026-12-01, QEMU with KVM, no NVIDIA GPU): the normal boot entry runs on Mesa as
  before, both NVIDIA entries load the driver modules, find no GPU and fall back to Mesa. The boot
  menu shows the entries on BIOS and UEFI. ISO 1.5 GB
- not tested yet: rendering on a real NVIDIA GPU (hybrid or not), real hardware, USB audio interfaces, MIDI controllers, two screens

## how it works

| file | |
|---|---|
| `live/auto/config` | live-build options (Debian 13, amd64, non-free firmware, hybrid ISO) |
| `live/bootappend` | kernel command line: live user, locale, keyboard, low-latency options |
| `live/config/bootloaders/` | boot menu for BIOS (isolinux) and UEFI (GRUB): timeout (3 s), NVIDIA entries |
| `live/config/package-lists/videoping-live.list.chroot` | the packages in the image |
| `live/config/hooks/live/0100-videoping-live.hook.chroot` | services, run inside the image during the build |
| `live/config/hooks/live/0200-nvidia.hook.chroot` | installs the NVIDIA driver, builds its kernel modules, and leaves it switched off |
| `…/usr/local/sbin/videoping-gpu`, `videoping-gpu.service` | turns the NVIDIA driver on at boot (`videoping.gpu=hybrid` / `nvidia`), or falls back to the free one |
| `live/config/includes.chroot/` | files copied into the image |
| `…/etc/systemd/system/getty@tty1.service.d/` | autologin of user `vj` on tty1 |
| `…/etc/profile.d/videoping-live.sh` | the login on tty1 runs `startx videoping-session` |
| `…/usr/local/bin/videoping-session` | the X session: Openbox, screens, USB automount, videoping in a restart loop |
| `…/usr/local/bin/videoping-screens` | turns on and arranges all connected screens |
| `…/usr/local/bin/videoping-live-info` | logs GPU, audio and MIDI devices to the journal |
| `…/etc/videoping-live/openbox*.xml` | window manager keys, menu, videoping window without a frame |
| `…/etc/security/limits.d/`, `…/etc/pipewire/pipewire.conf.d/` | realtime audio limits, PipeWire sample rates |
| `…/usr/local/bin/videoping-install-ndi` | installs the NDI runtime on the running system (menu: Install NDI runtime) |
| `scripts/ci-build.sh`, `.github/workflows/build-iso.yml` | the whole build in one go, and the GitHub build and release |
| `.github/workflows/follow-videoping.yml` | a new live release for every new videoping release, with the same number |

Why X11 and not Wayland: X11 with a small window manager behaves the same on every GPU and in
VMs, and it makes placing the output window on a second screen or projector simple.

Why Debian and not Ubuntu Studio: Ubuntu Studio is a full desktop with many audio and media
programs. Here a small system that boots straight into videoping is what's needed. Debian's
live-build makes it reproducible from a few text files, and Debian 13 has a current audio
stack (PipeWire 1.4, kernel 6.12) and the non-free firmware in the official archive.

## license

[GPL 3.0 or later](LICENSE), like videoping. The image contains Debian packages under their
own licenses, including non-free firmware and the proprietary NVIDIA driver (non-free,
[NVIDIA's license](https://www.nvidia.com/en-us/drivers/nvidia-license/linux/)).
