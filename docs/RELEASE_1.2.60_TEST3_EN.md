# Runtime 1.2.60 Test3: preserve the installed MOD set

[简体中文](RELEASE_1.2.60_TEST3_CN.md) | [Back to downloads](../README.md)

Build date: **2026-12-02**. Publication date: **2026-12-14**. For **Hasselblad X2D II 100C / OEM firmware 1.3.18.1 / Windows x86_64**.

This separate **prerelease candidate** does not replace the current 1.2.59 set. Test3 corrects Test2's upgrade policy: **upgrade the runtime only, preserve the installed MOD set, do not replace Pixel Shift and do not install standalone AF-C automatically.** This round has no physical-camera acceptance or new macOS build.

## Download and versions

Download and fully extract this file from the [Test3 Release Assets](https://github.com/Jimmy6Smiles/Hasselblad-X2DII-Extensions/releases/tag/runtime-1.2.60-upgrade159-preserve-mods-test3):

`X2DII-Runtime1.2.60-Upgrade159-PreserveMODs-Windows-Test3-Signed.zip`

SHA-256: `b6dc1d01b6a68af18222b71de11b8b1a4697fbb912b300b749f7082ca1a2d592`

| Component | Matched version / scope |
|---|---|
| Windows manager / common runtime | 1.2.60 Test3; Windows file version 1.2.60.3 |
| 400 MP Pixel Shift, including electronic-shutter AF-C | 1.2.5-rc16; original package and native payload unchanged |
| Optional standalone electronic-shutter AF-C | 1.1.0-rc1; mutually exclusive with Pixel Shift, never installed automatically |
| Multiple Exposure | 0.1.2-rc47; original package and native payload unchanged |
| In-camera Filters | 0.1.2-rc3; original package and native payload unchanged |
| Never Sleep | 1.0.1; original package and native payload unchanged |

The default `mods` directory lists five pinned original packages. **Listing never installs a package.** `compatible-mods` also retains unchanged copies of the four earlier optional packages; these do not install automatically. Check the supplied `VERSIONS.json`, `PACKAGING_VERIFICATION.json`, `SHA256SUMS.txt` and origin signature. GitHub's automatically generated Source code archive is not the installer.

## Upgrade the runtime on unchanged OEM firmware

On OEM firmware **1.3.18.1**, an **exact 1.2.59** installation with matching versions, ownership, factory backups, loaded components and transaction records can upgrade its runtime **without first uninstalling every MOD**. This does not admit other OEM firmware, unknown builds or unfinished transactions.

1. Exit Phocus and other managers, finish saving photos, and keep the camera powered in USB Phocus mode with normal live view.
2. Read state using Test3 and choose **Upgrade runtime from 1.2.59 / recover** (`从 1.2.59 升级公共接口／恢复`). It updates the runtime and matching load plans, retaining the existing Pixel Shift, Filters, Multiple Exposure and Never Sleep registrations and payloads. Absent features are not added.
3. Shut down and restart manually when prompted, reconnect and finish the same transaction on the same PC. Keep transaction records, backups, logs and the original bundle. On uncertain command completion, re-read state; do not reinstall or replay an old command.

This is a runtime upgrade, not an OEM firmware update. Changing OEM firmware still requires the [uninstall and residue checks before firmware updates](../INSTALL_UPGRADE_EN.md#before-updating-the-cameras-oem-firmware). Clean factory installations retain runtime-first provisioning followed by explicit MOD selection.

## Choose Pixel Shift or standalone AF-C explicitly

Pixel Shift already includes electronic-shutter AF-C. A runtime upgrade never chooses a replacement for the user:

- To switch to standalone AF-C, explicitly uninstall Pixel Shift, reboot/confirm, then install and confirm standalone AF-C.
- To switch back, uninstall standalone AF-C, reboot/confirm, then install Pixel Shift.
- The pair is mutually exclusive. The manager refuses a conflict, never removes the other one on your behalf, and retains the other registered MODs.

Factory lens capabilities remain authoritative. No brand, lens-ID, nonzero-aperture or focal-length gate is added, and manual-lens autofocus capability is never fabricated. Pixel Shift's image processing and file container are unchanged in this round; Pixel Shift still does not support HEIF.

## Settings, old Test2 and rollback boundaries

Filters preserve the actual installed recipe subset, current selection and strength. Multiple Exposure saves and restores four idle preferences: frame count, blend mode, retention and after-shoot behavior. No old capture session, job or shutter state is restored.

Pixel Shift retains its fixed implemented 400 MP resolution. Initial delay and stay-after-capture use their normal boot defaults. This update adds no cross-reboot persistence for those two RAM preferences; preserving a MOD does not preserve every in-memory state.

An unfinished Test2 AF-C replacement transaction is blocked. Recover/roll it back with its original Test2 bundle and PC archive first. Completed Test2 retained files can be recognized read-only and must not be deleted as ordinary cache.

**Roll back this runtime upgrade** restores the pre-upgrade 1.2.59 registration. It refuses to overwrite a MOD combination changed after the upgrade. Inactive migration files and PC archives remain after rollback; full runtime removal using an older 1.2.59 manager in that state has not been accepted. Retain this bundle and its PC recovery materials.

## Validation scope and origin

Offline tests execute the actual candidate, upgrade, interruption recovery, reboot confirmation, rollback and removal functions with filesystem/process/USB-completion/reboot fixtures. All 16 source 1.2.59 MOD subsets retain their original selection, producing 16 corresponding target subsets. The target runtime supports 24 valid combinations overall. Native/portable self-tests and GUI startup checks passed without camera USB use.

**This round has no Test3 physical-camera installation, reboot, Pixel Shift capture, AF-C tracking or third-party-lens acceptance.** Historical capture results do not validate Test3 or establish universal compatibility.

The Windows manager uses Nuitka native compilation and excludes installer Python sources/bytecode. Existing Ed25519 project signing proves origin and integrity, not Windows Authenticode, vendor approval, encryption or absolute reverse-engineering prevention. Pinned raw public-key SHA-256: `1288c2a763f2807df826e9266267c19f58c81e4f541543f15fa9ac6083b87c4c`.

Installer sources remain private. This round does not change native code in the [public Pixel Shift source repository](https://github.com/Jimmy6Smiles/Hasselblad-X2DII-400MP-Source). In-camera Filters author: [FarSails777](https://github.com/FarSails777). All third-party attribution, licenses and OEM rights remain applicable.
