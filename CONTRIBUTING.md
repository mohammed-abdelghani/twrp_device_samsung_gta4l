# Contributing

Thanks for improving TWRP support for `gta4l`.

## Before opening a pull request

- Keep changes scoped to the device tree. Do not commit `out/`, `.repo/`, downloaded dependencies, or generated images.
- Preserve the existing Apache-2.0 license headers in new or edited files.
- Update `twrp.dependencies` only when a required TWRP dependency or branch changes.
- Do not commit secrets, API keys, personal data, or device-specific credentials.

## Validation

Preferred validation is the same build used by CI, run from the synced TWRP source root:

```bash
export ALLOW_MISSING_DEPENDENCIES=true
export LC_ALL=C
. build/envsetup.sh
lunch twrp_gta4l-eng
m recoveryimage -j4
```

Expected artifacts:

```text
out/target/product/gta4l/recovery.img
out/target/product/gta4l/boot.img
```

For docs-only changes, run `git diff --check` and keep the README commands copy-pasteable.

## Pull request checklist

- [ ] Change is limited to the intended files
- [ ] Build succeeds, or the PR explains why it could not be run
- [ ] `recovery.img`/`boot.img` were produced when build changes were made
- [ ] No secrets or generated files are included
- [ ] Commit messages describe the device/recovery behavior being changed

## Reporting issues

Open a GitHub issue with:

- Device model (`SM-T505`) and codename (`gta4l`)
- Stock firmware/Android version
- Exact commands run and relevant output
- `out/verbose.log.gz` for build failures
- `adb logcat`, `fastboot`, or Odin/Heimdall output for flashing/runtime issues
