# Building Socrates firmware

Use a UniXNU checkout with the iOS 27.0.1 profile, the UniXNU-socrates device repository, and the matching firmware toolchain. Initialize this repository's pinned dependencies:

```sh
git submodule update --init --recursive
```

## Local files

Supply the three files listed in [local-inputs.sha256](local-inputs.sha256) at their listed paths. Use the verified Socrates ABL DTB from board bring-up. The UFP firmware and Secure Boot policy are available from the [upstream uefi-sheng source baseline](https://github.com/UniXNU/uefi-sheng/tree/20ac23d5e0937106c2129303dfc931b3390ae660) `20ac23d5e0937106c2129303dfc931b3390ae660`. These files are local inputs to the build. Verify them from this directory on macOS:

```sh
shasum -a 256 -c local-inputs.sha256
```

## Build through UniXNU

With UniXNU, the device repository, and this firmware repository checked out beside each other, run from the UniXNU root:

```sh
./unixnu defconfig socrates_ios27_defconfig -D ../UniXNU-socrates
./unixnu build firmware -D ../UniXNU-socrates --uefi ../uefi-socrates
```

Use the actual checkout paths for the device and firmware directories. The device profile selects the DSC and the expected FD path under `Build/socratesPkg/`. The Socrates DTB is checked against the device repository's hash during preflight.

For the toolchain and boot image stages, see [UniXNU firmware integration](https://unixnu.com/porting/uefi-firmware).
