# Upgrading Talos
When a new version of Talos is released it may be necessary to adjust the patches we are applying to the upstream repositories.

1. Make sure you're starting from a clean slate
```
make clean
```
2. Update the versions in the _Makefile_.
```
TALOS_VERSION = vX.XX.X         <-- siderolabs/talos tag
PKG_VERSION = release-X.XX      <-- siderolabs/pkgs tag or branch
PKG_REF = <commit>              <-- optional commit pin, checked out after cloning PKG_VERSION
SBCOVERLAY_VERSION = main       <-- talos-rpi5/sbc-raspberrypi5 tag or branch
SBCOVERLAY_REF = <commit>       <-- optional commit pin
EXTENSIONS ?= <space separated list of ghcr.io/siderolabs/<extension>:<version>@sha256:<digest>>
```
   * Talos pins the exact pkgs version it was built with in its _Makefile_ (`PKGS ?= vX.XX.X-NN-g<sha>`).
     Use that commit for `PKG_REF` (and its release branch for `PKG_VERSION`) so the kernel matches upstream.
     After `make checkouts`, `git -C checkouts/pkgs describe --tags` must print the same value.
   * `*_REF` variables can be left empty when `*_VERSION` is a tag. A `TALOS_REF` is available as well.
   * Extension versions come from the `siderolabs/extensions` tag matching `TALOS_VERSION` (`<category>/<name>/vars.yaml`,
     e.g. `container-runtime/gvisor/vars.yaml`, `storage/iscsi-tools/vars.yaml`); resolve the (multi-arch) digest with
     `crane digest ghcr.io/siderolabs/<name>:<version>`. **Always re-resolve the digest on every Talos upgrade, even when the
     extension version is unchanged**: siderolabs re-pushes the same tag rebuilt against the new rootfs. v1.15.0: `iscsi-tools:v0.2.0`
     is still `v0.2.0` but the 1.14 build links `libcrypto.so.3` and crash-loops `ext-iscsid` (`exit code 127`) on 1.15, which ships
     `libcrypto.so.4`. Check the binaries' `NEEDED` entries against the rootfs (`readelf -d iscsid | grep NEEDED`) for extensions that
     link dynamically (static ones, e.g. gvisor's `runsc`, are unaffected). Extensions that need kernel support (e.g. iscsi-tools needs
     `ISCSI_TCP`/`SCSI_ISCSI_ATTRS`) must have it enabled in the kernel config, either built in or listed in _hack/modules-arm64.txt_.
3. Clone all checkouts
```
make checkouts
```
4. Update patches as outlined below
5. Commit and push changes
```
git commit -am 'Talos upgrade to vX.XX.X'
git push
```
6. Create new tag
```
git tag vX.XX.X-rpi5
git push origin vX.XX.X-rpi5
```

## Pkgs
The [siderolabs/pkgs](https://github.com/siderolabs/pkgs) repository produces a set of packages which is used to build the rootfs. We are concerned about customizing the Kernel package, by using the [raspberrypi/linux](https://github.com/raspberrypi/linux) kernel.

The patch changes three files:

| File | Change |
|---|---|
| `Pkgfile` | `rpi_linux_ref` is the raspberrypi/linux ref to build (a `stable_YYYYMMDD` tag, or a commit SHA of an `rpi-X.Y.y` branch while no `stable_*` tag exists for that series), with matching `rpi_linux_sha256`/`rpi_linux_sha512`. Upstream's `linux_version` stays: it only feeds the SBOM/CPE metadata |
| `kernel/prepare/pkg.yaml` | Kernel source is downloaded from `https://github.com/raspberrypi/linux/archive/<rpi_linux_ref>.tar.gz` and extracted with `tar -xzf` |
| `kernel/build/config-arm64` | Upstream config + RPi5 customizations, normalized with `olddefconfig` |

1. Try to apply the patch. If it applies, only bump the kernel tag (step 3) if desired.
```
make patches-pkgs
```
2. If it doesn't apply, start from the new upstream files and re-apply the `Pkgfile` / `kernel/prepare/pkg.yaml` edits by hand.
   Pick a raspberrypi/linux `stable_*` tag on the same kernel series as upstream pkgs (`linux_version` in the upstream `Pkgfile`).
   If the RPi `stable_*` tags are still on an older series (v1.15.0: upstream 7.3, newest tag 6.18), pin a commit of the `rpi-<series>.y`
   branch instead; `git ls-remote https://github.com/raspberrypi/linux.git 'rpi-*'` lists the branches.
3. Compute the checksums of the source tarball
```
curl -fsSLO https://github.com/raspberrypi/linux/archive/<rpi_linux_ref>.tar.gz
shasum -a 256 <rpi_linux_ref>.tar.gz
shasum -a 512 <rpi_linux_ref>.tar.gz
```
4. Regenerate `kernel/build/config-arm64`. **Do not hand-merge the old config diff**, it contains auto-generated symbols of the old kernel.
   1. Extract the RPi delta: check out the *previous* pkgs version, apply the *previous* patch, and diff the patched against the stock
      `kernel/build/config-arm64` (`scripts/diffconfig` from the kernel tree). Keep the intentional customizations
      (see list below); drop compiler/tool versions (`CC_VERSION_TEXT`, `PAHOLE_VERSION`), `HAVE_*`/`ARCH_HAS_*` selects and
      symbols which only differ because upstream changed them in the meantime. Save it as a fragment in `checkouts/` (not committed).
   2. Apply the fragment on top of the new upstream `kernel/build/config-arm64` (`scripts/kconfig/merge_config.sh -m`, or
      simply replace/append the lines).
   3. Normalize the config against the RPi kernel source (only arm64 is needed):
```
cd checkouts/pkgs
make local-kernel-build TARGET_ARGS="--build-arg=KERNEL_TARGET=olddefconfig" PLATFORM=linux/arm64 DEST="kernel/build"
```
   4. Verify every fragment symbol survived `olddefconfig` with the requested value. Symbols that were renamed/removed
      upstream or have unmet dependencies are dropped silently and need to be fixed by hand.
   5. Make sure the patches in `kernel/build/patches/` still apply to the RPi source (`git apply --check -p1 <patch>` in the extracted tarball).
      A patch the RPi tree already contains (check with `git apply --check -p1 --reverse`, or grep for its symbols) is deleted in our
      pkgs patch instead of rebased. On the 7.3 kernel that removed `0001`/`0002` (`MACB_CAPS_PCIE_POSTED_WRITES`, the `IMR` read) and
      made the EEE patches (`0008`-`0011`) unnecessary; only `0003` (TX stall watchdog) was refit, its `macb.h` hunk by hand.
      Without docker, `make ARCH=arm64 LLVM=1 olddefconfig` in the extracted RPi tree (after applying `kernel/build/patches/`) does
      step 4.3; compiler- and pahole-dependent symbols (`CC_HAS_*`, `DEBUG_INFO_BTF`, `KSTACK_ERASE`, …) are then missing and are
      copied back from the stock config, which the real build recomputes anyway.
5. Commit and regenerate the patch
```
cd checkouts/pkgs
git commit -am 'Patched for Raspberry Pi 5'
git format-patch --output-directory "../../patches/siderolabs/pkgs" HEAD~1
```

The kernel image must be pushed as `kernel:$(PKGS_TAG)` (`git describe` of the patched pkgs checkout): the later `overlay` and
`installer` steps look it up under that name. Since pkgs `release-1.15`, its Makefile uses `$GITHUB_REF_NAME` as `TAG` on tag
builds, so our `kernel` target passes `TAG=$(PKGS_TAG)` explicitly. Verify with `make -n kernel` after `make checkouts patches`.

### Intentional kernel config customizations
* `CONFIG_CPU_FREQ_DEFAULT_GOV_ONDEMAND=y`
* BCM2712/RP1 platform: `BCM2712_IOMMU`, `BCM2712_MIP`, `PINCTRL_BCM2712`, `MFD_RP1`, `FIRMWARE_RP1`, `MBOX_RP1`, `RP1_PIO`,
  `PINCTRL_RP1`, `COMMON_CLK_RP1(_SDIO)`, `PWM_RP1`, `PWM_PIO_RP1`, `WS2812_PIO_RP1`, `SPI_RP2040_GPIO_BRIDGE`
* Raspberry Pi peripherals: `BCM2835_THERMAL`, `BCM2835_SMI(_DEV)=m`, `RASPBERRYPI_GPIOMEM`, `NVMEM_RASPBERRYPI_OTP`, `RTC_DRV_RPI`,
  `MFD_RASPBERRYPI_POE_HAT`, `GPIO_BCM_VIRT`, `I2C_BCM2708`, `FB_BCM2708`, `FB_RPISENSE`, `PWM_BRCMSTB`, `PWM_GPIO`, `SPI_GPIO`,
  `PINCTRL_MCP23S08`, `NETWORK_PHY_TIMESTAMPING`
* RPi-only sound/video/panel/legacy drivers (`SND_BCM2708_SOC_*`, `VIDEO_RP1_CFE`, `USB_DWCOTG`, …) explicitly disabled
* Storage, NIC, HID, MMC and virtio drivers (NVMe, AHCI, igb/ixgbe/i40e/ice, r8169, tg3, stmmac, sdhci, …) built in (`=y`)
  instead of upstream's `=m`

The page size intentionally stays at upstream's 4K (`CONFIG_ARM64_4K_PAGES=y`), like every other Talos arm64 kernel. Don't carry
over `CONFIG_ARM64_16K_PAGES` from the RPi `bcm2712_defconfig`: 16K pages break userspace that assumes 4K pages and
drop 4K-only options (`THP_SWAP`, `MESON_SM`, `DRM_XE`, …). After `olddefconfig`,
`git diff <stock> -- kernel/build/config-arm64 | grep -E '^[-+].*(PAGE|VA_BITS|MAX_ORDER|CONT_P|MMAP_RND)'` must print nothing.

## Talos
The [siderolabs/talos](https://github.com/siderolabs/talos) repository is where packages and Talos come together. We'll need to customise the list of available kernel modules to be copied in to the initramfs.

`make patches` applies every `*.patch` in `patches/siderolabs/<repo>/` in sorted order. Currently there is one talos
patch, `0001-Patched-for-Raspberry-Pi-5.patch`, which changes two files:

| File | Change |
|---|---|
| `hack/modules-arm64.txt` | RPi5 specific module list, regenerated on every upgrade (see below) |
| `pkg/machinery/constants/constants.go` | `DefaultKernelVersion` set to the release of the RPi kernel (e.g. `6.18.60-talos`) instead of upstream's. Not needed while the RPi kernel has upstream's version (v1.15.0: both `7.3.10-talos`) |

`DefaultKernelVersion` must match the module directory of our kernel (`/usr/lib/modules/<version>`, i.e. `VERSION.PATCHLEVEL.SUBLEVEL`
from the RPi source's `Makefile` + `CONFIG_LOCALVERSION`).

No GRUB patch is carried. The disk image's GRUB used to be built with the prefix `(hd0,gpt3)/grub`, so it only looked for `grub.cfg`
on whichever disk the firmware numbers first. With the PCIe port enabled, a CM5's NVMe is visible to U-Boot too and can come first,
which leaves GRUB at a bare `grub>` prompt when the image is on the eMMC. Talos 1.15.0 (`c01b48ae7`, "read GRUB config from the boot
disk") builds GRUB with the prefix `(,gpt3)/grub`, which GRUB resolves to the disk it was loaded from. This is a different mechanism from
`talosctl get bootdisk`, which only decides where META/STATE live.

**Acceptance test:** after an upgrade, boot the disk image on a CM5 with a blank NVMe fitted: it must reach Talos, not `grub>`. If it
doesn't, a patch that finds the BOOT filesystem by UUID (an early GRUB config using `search --fs-uuid`) is needed again.

### Overlay (sbc-raspberrypi5)
The overlay is used unpatched, pinned by `SBCOVERLAY_REF`. Its `config.txt` enables PCIe (`dtparam=pciex1`, `dtparam=pciex1_gen=3`),
so Linux sees an NVMe on a CM5. After building, check that the image's `config.txt` ends with those lines:
`mtype -i metal-arm64.raw@@1M ::/config.txt | tail -4`.

The disk image is generated with the overlay's `rpi5` imager profile (`profiles/rpi5/rpi5.yaml` in sbc-raspberrypi5,
`imager rpi5 ...` in the Makefile), like Image Factory does for upstream SBC overlays. It selects GRUB and `.xz` output.
Don't switch back to the `metal` profile: it uses sd-boot on arm64, and since Talos 1.14 sd-boot doesn't run the overlay
installer for disk images, so firmware, `u-boot.bin` and `config.txt` would be missing.

After building, check that the image's EFI partition contains `u-boot.bin`, `config.txt` and the firmware (`bcm2712-*.dtb`, `overlays/`), e.g. with `mdir -i metal-arm64.raw@@1M -/ ::/` (after `xz -d`). The image should have EFI, BIOS, BOOT and META partitions.

1. Try to apply the patches. If there are errors proceed to step 2, if not no further changes are needed.
```
make patches-talos
```
2. Build the kernel first (`make kernel`), the module list depends on the built kernel. (The Dockerfile only installs the *listed*
   modules, so a listed file that does not exist fails the build while an unlisted one is just left out.
   Without a built kernel, a static estimate of the `.ko` set follows from the kbuild `Makefile`s and the config: keep every upstream
   entry that the config still builds as `=m`, drop those it now builds in. v1.15.0 was first done this way and then checked against
   the `modules.dep` of the built kernel image, which restored the GPU/DMA modules (`vc4`, `v3d`, `panfrost`, `amdgpu`,
   `bcm-sba-raid`) together with their dependencies (the sound core modules and `snd-soc-hdmi-codec` for `vc4`, `amdxcp` for `amdgpu`).
   `modules.dep` already lists each module's full transitive dependencies. The kernel image is
   `<registry>/<user>/kernel:<pkgs describe>`; its layers can be read without docker through the registry API.) Then regenerate
   _hack/modules-arm64.txt_:
   * extract `/usr/lib/modules/<version>/` from the kernel image (`docker create` + `docker cp`),
   * keep the `modules.builtin`, `modules.builtin.modinfo` and `modules.order` index files,
   * keep every entry of the upstream list, plus the RPi specific modules of the previous patch, that exists as `.ko`
     in the built tree (modules built in with `=y` disappear),
   * add the dependencies of every listed module (`modules.dep`): talos runs `depmod --errsyms -w` and fails on any warning.
```
cd checkouts/talos
cp <updated modules-arm64.txt> hack/modules-arm64.txt
# set DefaultKernelVersion to the RPi kernel release, e.g. "6.18.60-talos"
$EDITOR pkg/machinery/constants/constants.go
git commit -am 'Patched for Raspberry Pi 5'
git format-patch --output-directory "../../patches/siderolabs/talos" HEAD~1
```
