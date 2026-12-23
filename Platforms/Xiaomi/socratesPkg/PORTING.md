> Historical bring-up notes. The snapshots and stock device-tree inputs mentioned here are local. Use [Building.md](../../../Building.md) for the current workflow.

# socrates bring-up package (Xiaomi Redmi K60 Pro / `socrates`, SM8550 "kalama")

This package adds `socrates` to Project Silicium Mu-Silicium. It was created by
reading the `sheng` (Xiaomi Pad 6S Pro, same SM8550 SoC) port as the reference,
and by deriving the board inputs from the socrates images that were provided:

* `boot_a.img`  - stock Android boot image (header v4, kernel only)
* `dtbo_a.img`  - stock Qualcomm DTBO partition (57 FDT entries)

No socrates stock UEFI/`uefi` partition was provided, so the vendor module set
is the same-SoC **QRD8550** set (`Binaries/qrd8550`). Everything else in this
package is socrates-specific.

## Files

```
Platforms/Xiaomi/socratesPkg/
  socrates.dec / .dsc / .fdf / DeviceBuild.py
  Include/APRIORI.inc, DXE.inc, RAW.inc     (SM8550 driver order, Binaries/qrd8550)
  Library/MemoryMapLib/                     (kalama DDR + ABL hand-over map)
  Library/ConfigurationMapLib/              (SM8550 numeric config map)
Resources/Configs/socrates.toml             (FD 0xA7100000/3 MiB, header v4)
Resources/DTBs/socrates.dtb                 (boot DTB, see below)
Resources/DTBs/socrates.dts                 (decompiled source of the above)
Resources/DTBs/stock/socrates-dtbo-entry51.dtb  (untouched stock overlay, evidence)
```

## DTB: why it is a merge and not one `dtc` run

`dtbo_a.img` is an Android *DTBO* partition: every one of its 57 FDT entries is
an **overlay**, not a full device tree.

* each entry is a `/dts-v1/` blob whose top-level nodes are `fragment@N`;
* every fragment has `target = <0xffffffff>` (an unresolved phandle) and the
  real target symbol names are listed in the `__fixups__` node;
* the overlay has no `/memory`, no `/soc`, no `/reserved-memory` - those come
  from the base DTB that the Xiaomi bootloader keeps in SRAM ("XBL DT",
  `0x81A00000` region, 256 KiB) and merges at boot time.

So `dtc -I dtb -O dts` on `dtbo_a.img` gives a 74-fragment overlay that cannot
boot anything by itself. The base DTB is in neither `boot_a.img` (header v4
has no dtb field, and no FDT magic exists in the image) nor `dtbo_a.img`.

What was done instead (`work/make_socrates_dtb.py`, kept in the session):

1. Parse the big-endian DTBO header (magic `0xd7b7ab1e`) and list all 57
   entries. The socrates board has three:
   | entry | qcom,msm-id | note |
   |---:|---|---|
   | 50 | `0x25c 0x20000` | alternate SoC id |
   | 51 | `0x207 0x20000 0x207 0x10000 0x218 0x20000 0x218 0x10000` | **SM8550-AB/-AC main entry, used** |
   | 52 | `0x258 0x20000 0x259 0x20000` | other SoC ids |
2. Take entry 51 as the stock socrates overlay.
3. Apply it with `fdtoverlay` onto the kalama base DTB that Mu-Silicium already
   ships for a **sibling Xiaomi kalama device**: `Resources/DTBs/nuwa.dtb`
   (Xiaomi 13). That DTB is a full merged kalama tree compiled with `-@`
   (`__symbols__` present), same `board-id 0x10008`, same base DTS include
   closure, so all 631 overlay fixups resolve - the merge is equal to what the
   stock bootloader does, except that the *no* socrates overlay remains on top.
4. Restore the root properties that libfdt does not copy from the overlay root
   (`model`, `qcom,msm-id`, `qcom,board-id`, `xiaomi,miboard-id`), drop the base
   device's runtime fixups (`linux,initrd-start/end`, `kaslr-seed`) and set a
   neutral `bootargs`.

Result: `socrates.dtb` (1,003,766 bytes) with model
`Qualcomm Technologies, Inc. 8550 socrates`, the stock `cont_splash_region`
(`0xB8000000` + `0x2B00000`, the buffer ABL keeps scanning out), the stock M11
`m11_42_02_0a` 1440x3200 dual-DSI DSC panel nodes, goodix touch, cameras, etc.

The memory node is inherited from the nuwa base: `ddr_size = 0x0c` (12 GiB),
matching the chosen socrates RAM variant. For 8 GiB and 16 GiB devices this node
must be adjusted.

### Replacing the base with the real one

If a stock socrates UEFI image or a socrates `/sys/firmware/fdt` dump becomes
available, the correct base DTB is the one ABL merges (`dtb`/XBL DT region).
`fdtoverlay -i <real_base>.dtb -o socrates.dtb stock/socrates-dtbo-entry51.dtb`
plus the four `fdtput` commands in `make_socrates_dtb.py` reproduce this package
without the nuwa stand-in.

The LineageOS/vendor DTS was deliberately **not** used as the source for any
board data in this port.

## Memory map

`MemoryMapLib.c` is the Project-Silicium SM8550 QRD8550 map. It already places
the ABL hand-over regions the same way Xiaomi kalama devices use them:

* `FD Reserved` `0xA7000000` + 1 MiB, `UEFI FD` `0xA7100000` + 3 MiB
  (BootShim copies the FD here),
* stack `0xA760D000`, SEC/DXE heaps and FV region up to `0xA8000000`,
* `Display Reserved` `0xB8000000` + `0x2B00000`, matching socrates' stock
  `cont_splash_region` exactly.

Only the first 4 GiB are described. The second DRAM bank is left to the OS,
which is safe on every socrates RAM variant. socrates' own `uefiplat.cfg`
(which the sheng port used to reconcile 27 regions) is not available, so the
resolution of the remaining `NOMAP`/PIL gaps is still a TODO.

## Build

```bash
cd Mu-Silicium
python3 build_uefi.py -d socrates -r RELEASE
# -> Build/socratesPkg/RELEASE_CLANGPDB/FV/SILICIUM_UEFI.fd
# -> Mu-socrates.img   (gzip(BootShim + FD) + socrates.dtb, Android header v4)
```

The delivered `Mu-socrates.img` additionally carries the sheng GIC workaround:

```bash
git -C Mu_Basecore apply /abs/path/to/Resources/MuPatches/Gic-Spurious.patch
python3 build_uefi.py -d socrates -r RELEASE
```

Both variants build with 49 FFS images verified (`PROGRESS - Success`); the FD
differs only by that one driver.

### Host environment notes (WSL, this machine)

* The Mu build wants Python 3.11+; a venv with `pip-requirements.txt` was used
  (`python3` is 3.14 on Ubuntu 26.04 and the system pip conflicts with Debian
  packages such as `rich`, so use a venv).
* `stuart_update` needs `mono-devel` for its NuGet client, and the Mu NuGet
  feed (`pkgs.dev.azure.com/projectmu`) can be unreachable from some networks.
  If `mu_nasm@20016.1.1` fails to fetch, seed the NuGet global cache with the
  system nasm (the AARCH64 build does not use it):

  ```bash
  mkdir -p ~/.nuget/packages/mu_nasm/20016.1.1/mu_nasm/linux-x64
  cp /usr/bin/nasm ~/.nuget/packages/mu_nasm/20016.1.1/mu_nasm/linux-x64/nasm
  ```

* The openssl submodule drags in `krb5`, `fuzz`, `quiche` and `gost-engine`
  submodules that the firmware does not need; emptying
  `Silicon/Silicium/OpensslPkg/Library/OpensslLib/openssl/.gitmodules` before
  the first build saves a lot of download time.

## Test without flashing

```bash
fastboot boot Mu-socrates.img
```

`fastboot boot` does not touch any partition. The sheng notes apply to this SoC
family: the first non-stock firmware can stall right after `MMU: enabled`
because of a spurious GIC interrupt (`Resources/MuPatches/Gic-Spurious.patch`)
and because SPSel=0 is inherited from ABL; those are Mu-common changes, not
socrates package changes.

## UniXNU boot manager

Without a UEFI-bootable OS the stock Mu boot manager prints
`No Operating System Found! Please make sure that an OS is Installed.`
(`PlatformBootManagerUnableToBoot()`), stalls 10 s and resets. That is why a
first boot with only Android installed reboots. The UniXNU build replaces that
dead end with a real boot manager:

* `UniXNUPkg/Application/UniXNU/UniXNU.inf` (UEFI application, the UI),
* `UniXNUPkg/Driver/UniXNUDxe/UniXNUDxe.inf` (registrar: publishes a `Boot####`
  option for the application and puts it first in `BootOrder`),
* `DarwinBootPkg/Driver/DarwinBoot.inf` (Darwin/Linux loader driver),
* `UniXNULib` from `package/UniXNUPkg/Library/UniXNULib` and `FdtLib` from
  `MdePkg/Library/BaseFdtLib`.

Location: the UniXNU checkout is expected at `<Mu-Silicium>/../UniXNU`
(`UNIXNU_ROOT` overrides it). `DeviceBuild.py` adds two package roots:
`<UNIXNU_ROOT>/package` (UniXNUPkg) and `<UNIXNU_ROOT>/drivers/DarwinBoot`
(DarwinBootPkg). Only the `drivers/DarwinBoot` submodule has to be initialised;
the others are not referenced by this build.

The built image has 52 FFS images instead of 49 (the three UniXNU modules are
the difference) and the FD contains the `UniXNU` / `unixnu.toml` strings.

Observed on hardware (`fastboot boot`): the UniXNU 0.1.0 menu appears with
"built-in configuration", `drivers 0 loaded / 0 failed`, `kits 0`, `acpi 0` and
`no boot entry found`. That is the expected Stage-2 result: SEC/PEI/DXE, GOP,
the registrar and the UI all work, but there is no FAT volume on the phone
(Android partitions are f2fs/ext4), so UniXNU has no `\EFI\UniXNU\unixnu.toml`
or payload to read.

The DEBUG log adds two facts:

* UFS is alive: `UFSDxe.efi` loads, asks the PMIC for `ufs_vcc`/`ufs_vccq`/
  `ufs_vdda`/`ufs_vdda_core`, and `Fat.efi` reports an installed FAT filesystem
  on a UFS partition - so a FAT image at the start of `userdata` is visible.
* USB is not usable as a host: the QRD8550 USB stack configures the port as a
  device (`UsbConfigLibOpenProtocols ... (DEVICE Mode), Lane 1 CC2`) because the
  phone is attached to the PC for `fastboot boot`; a stick is never enumerated.
  Expect QRD8550-blob noise too (Qsee/TZ diag failures, `SPSSDxe` load error,
  `Error: Image at ... No mapping`); these do not block the UniXNU stage.

`test-esp/` / `test-userdata/` in the delivery are the volume tests for a FAT32
USB stick and for a FAT32 image at the start of `userdata` (the second one is
destructive to Android data but is the path that works on this firmware). The
next real step is a payload volume plus a device repository
(`UniXNU-socrates`, modeled on `UniXNU-sheng`).

Build a diagnostic image with on-screen UEFI logging with:

```bash
python3 build_uefi.py -d socrates -r DEBUG -c
```

`SiliciumPkg.dsc.inc` selects `FrameBufferSerialPortLib` + `BaseDebugLibSerialPort`
for DEBUG targets, so every `DEBUG()` line is drawn on the `0xB8000000`
framebuffer (there is no exposed UART). `socrates.dsc` sets
`PcdFrameBufferDelay = 10000` (10 ms per line) so the scroll can be filmed.

Use `-c` (clean) whenever a build only changes PCDs or common libraries:
`build_uefi.py` reuses `Build/<Pkg>` and GenFds was observed to keep a stale
`SILICIUM_UEFI.fd` while its FV had already been rebuilt, which silently
produced an old payload (hit while adding `PcdFrameBufferDelay`). The delivered
images were built with `-c`.

What this does **not** do: it does not create the UniXNU device payload. The
boot manager finds its entries through `\EFI\UniXNU\unixnu.toml` plus kernel /
userdata images produced by the UniXNU build driver (`./unixnu build kernel`,
XNU steps need macOS or the project's macOS GitHub workflow). With the embedded
manager but no payload, the UI starts and reports that there is nothing to boot.
UniXNU also reads its device tree from the `gFdtTableGuid` EFI configuration
table; the sheng tree adds a SEC-side `x0` entry-arg HOB for that hand-over
(`gSiliciumEntryArgHobGuid`, `Silicon/Silicium/SiliciumPkg/Sec/Sec.c`,
`AArch64/ModuleEntryPoint.S`, `SiliciumPkg.dec` + `QcomPkg.dec`
`PcdBuildXblHobs`), which this package has **not** ported yet. The appended
`socrates.dtb` still reaches ABL/the OS path as before; only the in-firmware DT
consumer is missing.

## Known gaps / next steps

1. **Vendor modules are QRD8550's.** UFS, clocks, RPMh, charger etc. are SM8550
   BSP code but not socrates-tuned. Extract socrates' `uefi`/`xbl` partition
   with UEFIReader, keep GUID/PE/DEPEX, drop it under `Binaries/socrates`, and
   switch the `INF Binaries/qrd8550/...` paths to `Binaries/socrates/...`.
2. **ACPI tables are QRD8550's** (`qrd8550/AcpiTables.inf`). The sheng port
   solved this by generating ACPI from the vendor stack (UniXNU); socrates'
   real tables are not available yet.
3. **Display is `SimpleFbDxe`** on the ABL-provided splash buffer, like the
   sheng default (`SHENG_VENDOR_HW = 0`). A custom DisplayDxe chain needs the
   stock socrates panel XMLs and DEPEX glue.
4. **DTB in-firmware hand-over** (sheng's `gSiliciumEntryArgHobGuid`) not ported;
   add it if a UniXNU payload needs platform data from the appended DTB.
5. **No on-hardware validation** beyond reaching the boot-manager prompt.
6. `Resources/Configs/socrates.toml` assumes the 4 MiB/3 MiB FD window at
   `0xA7000000`. If ABL on socrates uses another window, both the map and the
   BootShim must be changed together.

## Current UniXNU integration (macOS build)

The package is now built through the UniXNU resolver rather than
`build_uefi.py`:

```sh
./unixnu build firmware --device ../UniXNU-socrates --uefi ../uefi-socrates
```

`UniXNU-socrates/board.toml` supplies the FD defines, the GIC patch and the
package path list. The ACPI table package resolves through
`Silicium-ACPI/Platforms/Qualcomm`, which must stay in that package list.

The DSC/FDF now include `UniXNUPkg/Driver/UniXNURamDiskDxe`. It publishes the
FDT initrd as Block I/O and, with DiskIoDxe and FatPkg, exposes the payload
filesystem. This module is reused from uefi-sheng; it replaces the older
assumption that the boot manager had to find a FAT volume by itself.

Build prerequisites on macOS are `clang`, `lld-link`, `llvm-lib`, `llvm-rc`
(LLVM 19 tested), `make` and Python 3.11. Paths with spaces break the EDK II
Makefiles, so build from a workspace path without spaces.
