# Agent instructions

## Responsibility

Maintain socrates UEFI integration, memory reservations, platform
initialization, firmware packaging, and hardware handoff.

## Required reading

1. Read README.md, Building.md, and Platforms/Xiaomi/socratesPkg/PORTING.md.
2. Read [firmware integration](https://unixnu.com/porting/uefi-firmware),
   [porting steps](https://unixnu.com/porting/steps), and
   [SM8550](https://unixnu.com/porting/sm8550).
3. Read [porting](https://unixnu.com/porting/), the
   [repository specification](https://unixnu.com/porting/device-repository),
   [component catalog](https://unixnu.com/reference/components), and
   [device-tree specification](https://unixnu.com/porting/device-tree).
4. Read the selected component README, build interface, and implementation.
5. Read [payload](https://unixnu.com/concepts/payload),
   [building](https://unixnu.com/building), and
   [bring-up](https://unixnu.com/porting/bring-up) before image assembly.
6. Read the [migration guide](https://unixnu.com/porting/migration) for migration.

## Implementation

Inspect existing SoC support and catalog components before adding code.
Keep common SM8550 operations in shared support and socrates peripheral policy
in this repository or UniXNU-socrates, according to the execution stage.
Preserve protocol GUIDs, runtime identifiers, and firmware filenames.

Reuse the sheng firmware integration where the hardware matches: the memory
window layout, SimpleFbDxe GOP handoff, GIC workaround and UniXNU/FAT stack are
shared. Do not reuse sheng panel data, touch controller paths or GPU power
values; the K60 Pro uses an M11 42 02 0a panel and a Goodix GT9916.

Maintain the documentation site in UniXNU and link its relevant pages here.

## Verification

Build with `./unixnu build firmware --uefi ../uefi-socrates` using the selected
device and OS profiles. Run `UniXNU-socrates/scripts/check-socrates-config.py` with
`UNIXNU_UEFI` set. Report build commands, revisions, required inputs, and
results. Record hardware boot and peripheral observations with the device and
firmware configuration.

## Device porting record

The firmware section of the socrates porting record in `UniXNU-socrates`
records handoff inputs, development findings, evidence and completion criteria.
Update `UniXNU-socrates/porting.toml` when firmware work changes those inputs or
results. Maintainers and agents use the [same workflow](https://unixnu.com/porting/records).
