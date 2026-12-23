# uefi-socrates

Mu-Silicium UEFI platform source for the Xiaomi Redmi K60 Pro (`socrates`, SM8550). This package supplies the board memory map, ABL framebuffer handoff, and UniXNU firmware volume integration.

- `Platforms/Xiaomi/socratesPkg/` contains the DSC, FDF, board libraries, and driver lists.
- `Resources/Configs/socrates.toml` sets the 3 MiB FD window at `0xA7100000` and Android boot image header v4.
- `Binaries` is pinned to the upstream Device-Binaries repository. The platform references its QRD8550 modules. The ACPI submodule supplies reference QRD8550 tables.
- The original source notices and [license](LICENSE) apply. Submodules retain their own licenses.

See [Building](Building.md) for local inputs and commands, and [Porting notes](Platforms/Xiaomi/socratesPkg/PORTING.md) for the board's bring-up history. The source snapshot has been checked against the local UniXNU device configuration. A clean firmware build and a hardware boot with this snapshot are pending.
