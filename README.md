# TWRP Device Tree for Samsung Galaxy Tab A7 2020 (`gta4l`)

[![TWRP build](https://github.com/mohammed-abdelghani/twrp_device_samsung_gta4l/actions/workflows/twrp.yml/badge.svg?branch=main)](https://github.com/mohammed-abdelghani/twrp_device_samsung_gta4l/actions/workflows/twrp.yml)

TWRP device tree for the Samsung Galaxy Tab A7 2020 Wi-Fi (`SM-T505`, codename `gta4l`) based on TWRP's Android 12.1 minimal manifest. It builds `recovery.img` and `boot.img` artifacts for installing a custom recovery used for backup, restore, flashing, and partition maintenance.

## Contents

- [Device information](#device-information)
- [Requirements](#requirements)
- [Build from source](#build-from-source)
- [Expected output](#expected-output)
- [Install on device](#install-on-device)
- [Project structure](#project-structure)
- [Configuration and environment](#configuration-and-environment)
- [Testing](#testing)
- [Contributing and issues](#contributing-and-issues)
- [License](#license)

## Device information

| Item | Value |
| --- | --- |
| Device | Samsung Galaxy Tab A7 2020 Wi-Fi |
| Model | `SM-T505` |
| Codename | `gta4l` |
| SoC platform | Qualcomm `bengal` / Adreno 610 |
| TWRP base | `twrp-12.1` minimal manifest |
| Lunch target | `twrp_gta4l-eng` |
| Build output | `out/target/product/gta4l/` |

## Requirements

- 64-bit Linux. Ubuntu 22.04/24.04 LTS is recommended; CI uses `ubuntu-latest`.
- Python 3.8+ (`python3`; `python-is-python3` provides the `python` symlink some tools expect), Git, `repo`, Make, GCC/G++, and multilib development packages.
- About 100 GB free disk space and 16 GB RAM recommended. CI adds 8 GB swap and builds with `-j4`.
- Optional: `adb` and `fastboot` for testing or flashing.

Install the build dependencies:

```bash
sudo apt update
sudo apt install -y \
  bc bison build-essential ccache curl flex g++-multilib gcc-multilib git gnupg \
  gperf imagemagick lib32z1-dev libelf-dev libncurses-dev libssl-dev libxml2-utils \
  lz4 lzop pngcrush rsync schedtool squashfs-tools xsltproc zip zlib1g-dev \
  python3 python-is-python3

# Optional, only if you plan to flash/test from a PC
sudo apt install -y adb fastboot
```

Install the Repo tool:

```bash
mkdir -p "$HOME/bin"
curl -fsSL https://storage.googleapis.com/git-repo-downloads/repo -o "$HOME/bin/repo"
chmod +x "$HOME/bin/repo"
```

## Build from source

These commands mirror `.github/workflows/twrp.yml` and use a local manifest so `repo sync` fetches this device tree directly.

```bash
mkdir -p "$HOME/twrp-gta4l" && cd "$HOME/twrp-gta4l"

"$HOME/bin/repo" init --depth=1 \
  -u https://github.com/minimal-manifest-twrp/platform_manifest_twrp_aosp.git \
  -b twrp-12.1 --no-clone-bundle

mkdir -p .repo/local_manifests
cat > .repo/local_manifests/twrp_gta4l.xml <<'EOF'
<manifest>
  <remote name="gta4l-device-tree" fetch="https://github.com/" />
  <project
    path="device/samsung/gta4l"
    name="mohammed-abdelghani/twrp_device_samsung_gta4l"
    remote="gta4l-device-tree"
    revision="main" />
</manifest>
EOF

"$HOME/bin/repo" sync -c -j4 --no-tags --force-sync --no-clone-bundle

export ALLOW_MISSING_DEPENDENCIES=true
export LC_ALL=C
. build/envsetup.sh
lunch twrp_gta4l-eng
m recoveryimage -j4
```

During `lunch`, TWRP roomservice reads `twrp.dependencies` and fetches the required Qualcomm common repositories for `android-12.1`.

## Expected output

A successful build creates:

```text
out/target/product/gta4l/recovery.img
out/target/product/gta4l/boot.img
```

Verify the artifacts:

```bash
ls -lh out/target/product/gta4l/recovery.img out/target/product/gta4l/boot.img
```

The GitHub Actions workflow uploads the same two files as the `twrp-gta4l-recovery` artifact on successful builds.

## Install on device

Only flash a recovery image if you understand the device's bootloader state and have a backup. Samsung devices commonly use Odin/Heimdall download mode rather than fastboot.

If your bootloader exposes fastboot:

```bash
fastboot flash recovery out/target/product/gta4l/recovery.img
fastboot reboot recovery
```

For Samsung download mode, package/flash through the supported Samsung toolchain instead of using fastboot.

> Security note: `BoardConfig.mk` sets `androidboot.selinux=permissive` for this recovery. Use the image only for recovery operations and reflash stock images when finished.

## Project structure

| Path | Purpose |
| --- | --- |
| `BoardConfig.mk` | Partition layout, kernel/dtb/dtbo, recovery, encryption, and TWRP flags. |
| `twrp_gta4l.mk` | Product makefile and device identity (`SM-T505`, `gta4l`). |
| `device.mk` | Packages and platform inheritance for the device. |
| `AndroidProducts.mk` | Registers the `twrp_gta4l-eng` lunch target. |
| `system.prop` | Device props such as model/display/rotation values. |
| `twrp.dependencies` | Extra TWRP dependencies fetched by roomservice during `lunch`. |
| `prebuilt/` | Prebuilt kernel, DTB, and DTBO images. |
| `recovery/` | Recovery init scripts, fstab/wipe config, flags, and bundled firmware/libs. |
| `.github/workflows/twrp.yml` | CI build that produces `recovery.img` and `boot.img`. |

## Configuration and environment

This project does not require API keys, passwords, or signing secrets.

| Variable / file | Purpose |
| --- | --- |
| `ALLOW_MISSING_DEPENDENCIES=true` | Required for the minimal TWRP manifest; also set in `BoardConfig.mk`. Export it before `build/envsetup.sh`. |
| `LC_ALL=C` | Recommended to avoid locale-related build issues. |
| `USE_CCACHE=1` | Optional compiler cache speed-up when `ccache` is installed. |
| `.env.example` | Optional template documenting the shell variables above; no secrets are included. |

## Testing

There are no unit tests in this device tree. Validation is the end-to-end Android/TWRP build:

- CI: `.github/workflows/twrp.yml` builds `twrp_gta4l-eng` on Ubuntu and uploads `recovery.img`/`boot.img`.
- Local smoke test: run the build commands above, then confirm both output images exist.
- For documentation-only changes, `git diff --check` should be clean.

## Contributing and issues

See [CONTRIBUTING.md](CONTRIBUTING.md) for the contribution workflow.

Report bugs with:

- Device model and firmware/Android version
- Exact build command and failure output
- `out/verbose.log.gz` when available
- `fastboot`/`adb`/Odin output if flashing was involved

Issue tracker: <https://github.com/mohammed-abdelghani/twrp_device_samsung_gta4l/issues>

## License

Apache License 2.0. See the license headers in the source files and <https://www.apache.org/licenses/LICENSE-2.0>.
