# Firmware upgrade and installation guide

English | [简体中文](INSTALL_UPGRADE_CN.md)

## Installation reliability and support

Disconnections, installation failures and recovery issues across different users' setups have not been fully resolved. The author currently has limited spare time and cannot provide individual remote troubleshooting for every user. Early adoption is recommended for users who can use AI tools to read logs, verify files and understand recovery procedures. If you prefer to avoid troubleshooting, please wait for a later version. AI assistance does not guarantee correctness: bypassing checks, forcing overwrites or deleting whole directories is not a substitute for diagnosis.

This is unofficial, experimental software. Its GitHub Release status does not imply universal compatibility or trouble-free operation. Back up your photos and keep the battery adequately charged. The manager does not automatically take photos or restart the camera; follow its explicit instructions for manual actions.

## Test3: runtime-only upgrade on unchanged OEM firmware

The [signed Windows runtime 1.2.60 Test3 bundle](https://github.com/Jimmy6Smiles/Hasselblad-X2DII-Extensions/releases/tag/runtime-1.2.60-upgrade159-preserve-mods-test3) is a separate prerelease for X2D II 100C / OEM firmware **1.3.18.1**. Build date: **2026-12-02**; publication date: **2026-12-14**. The current 1.2.59 set and older download entries remain available. This round has no Test3 physical-camera acceptance or new Mac build.

**Upgrading verified runtime 1.2.59→1.2.60 on the same OEM firmware does not require uninstalling every MOD first.** This is distinct from changing the camera's OEM firmware in the next section.

1. Extract the complete Test3 bundle. Exit Phocus and other managers, finish saving photos, and keep the camera powered in USB Phocus mode with normal live view.
2. Read state and choose **Upgrade runtime from 1.2.59 / recover** (`从 1.2.59 升级公共接口／恢复`). The manager checks versions, factory backups, loaded components and transaction ownership. Pixel Shift and the other existing MOD registrations and payloads are retained; standalone AF-C is not added automatically. Unknown configurations or unfinished transactions stop rather than being forcibly overwritten.
3. Shut down and restart manually only when prompted, then reconnect and finish the same transaction on the same PC. Keep backups, logs and the original package. If command completion is uncertain, re-read state; do not reinstall or replay the command.
4. After runtime acceptance, choose features explicitly. The five entries in `mods` do not install themselves. Pixel Shift already includes electronic-shutter AF-C. To switch to standalone AF-C, explicitly uninstall Pixel Shift, reboot/confirm, then install standalone AF-C; reverse those steps to switch back. The pair is mutually exclusive, and the manager never removes the other one on your behalf.

Setting scope: the installed filter recipe subset, selection and strength are preserved. Multiple Exposure restores four idle preferences: count, blend mode, retention and after-shoot behavior, without restoring an old capture job. Pixel Shift's initial delay and stay-after-capture preference retain their normal boot defaults; this update adds no cross-reboot persistence for them.

An unfinished Test2 AF-C replacement transaction must first be recovered/rolled back using its original Test2 bundle and PC archive. See the [Test3 notes](docs/RELEASE_1.2.60_TEST3_EN.md) for rollback boundaries and validation scope. The **Current 1.2.59 paired upgrade** section below still describes the original 1.2.59 manager, not this Test3 route.

## Before updating the camera's OEM firmware

**Uninstall the old MODs and shared runtime before updating firmware.**

1. While the old firmware still works, use the matching manager to uninstall all old MODs. Reboot when prompted and complete uninstall verification. Disabling a MOD, deleting its package from your computer or seeing its menu disappear does not constitute a completed uninstall.
2. After all MODs have been removed, uninstall the old shared runtime, reboot and verify. Do not forcibly remove a runtime that installed features still depend on.
3. Read the camera state again. Use **Detect / Clean Residues** (`检测 / 清理残留`) and **Export Read-only Diagnostics** (`导出只读诊断`) to inspect old installation traces. Check **both `/data` and `/system`** for old feature directories, installation records, unfinished transactions, staging files, backups and startup configuration. Check whether processes still load old components. Startup entries and libraries can remain even when the list says “Not installed.”
4. Detection covers known locations; it does not certify that the entire filesystem is free of residues. If files are unknown, hashes differ, a transaction is unfinished or a check fails, preserve PC backups and logs, establish ownership and complete recovery first. Do not proceed with the firmware update or bulk-delete paths based on their names. Photos and SSD/CFE image directories are not cleanup targets.
5. Once the old MODs, runtime and startup-affecting residues have been handled, confirm that factory live view and ordinary shooting work. Then update firmware using Hasselblad's official procedure. **Flashing OEM firmware is not a substitute for uninstalling: `/data` may survive the update.**

If you already updated firmware, do not blindly run uninstall commands intended for the old firmware. Start with read-only diagnostics and recover according to the actual firmware and residue state.

## Current 1.2.59 paired upgrade

Download the [complete signed 1.2.59 Windows bundle](https://github.com/Jimmy6Smiles/Hasselblad-X2DII-Extensions/releases/tag/mod-manager-runtime-1.2.59-20261127). Retain all resources, `mods`, `rollback-mods` and PC transaction backups. The supported source is the exact accepted **public 1.2.43 set with all four MODs**. The target is runtime 1.2.59, Pixel Shift rc16, Multiple Exposure rc47, Filters rc3 and Never Sleep 1.0.1. Arbitrary older versions and missing-MOD sets are not upgrade sources.

Exit Phocus and other managers, read camera state and select paired upgrade/recovery. Restart manually when prompted, then resume verification on the same PC. Preserve an uncertain operation and resume its owning transaction rather than repeating installation. Before MOD changes/removal or runtime uninstall, roll back the matched set to 1.2.43, then use its matching manager and supported rollback route.

See the [1.2.59 notes](docs/RELEASE_1.2.59_EN.md) for functionality, offline migration checks and device validation scope. There is no new Mac build. The 1.2.42 instructions below are retained only for their historical matched set.

## Historical 1.2.42 installation

- Supported camera and firmware: **X2D II 100C / OEM firmware 1.3.18.1 only**. Historical 1.3.16.2 downloads are for their original environment, not this set.
- Download the [Windows 1.2.42 full bundle](https://github.com/Jimmy6Smiles/Hasselblad-X2DII-Extensions/releases/tag/mod-manager-runtime-1.2.42-20261107) and fully extract it to a writable folder. Keep the supplied resources and `mods` directory together. No new Mac build is provided. Historical Apple Silicon Test17 is for its older 1.2.39+fm.3 environment and cannot install this 1.2.42/RC13 set.
- Close Phocus and other camera utilities. Run only one manager. Connect USB, select the camera's Phocus tethering mode and return to live view.
- Read the camera state, then select **Detect Shared Runtime** (`检测公共接口`). Follow the prompts to install the embedded **1.2.42** runtime, manually reboot and complete verification. Then install the matched MODs. The installer owns the common startup configuration; MODs register their own components. Do not put the shared runtime in the `mods` folder as a separate MOD.
- The Windows full bundle includes all four matched MODs. Keep one version per feature. Do not mix files from different runtime sets merely because their displayed feature versions match.
- For an installed formal **1.2.41** matched set, read state in the new manager and choose **Paired Upgrade / Recovery** (`配套升级／恢复`). Migration requires the exact approved combination and records. It preserves the other installed MODs, settings and photographs, without adding absent MODs. Reboot normally when prompted, return to live view and resume verification. Keep the original manager and PC backups until acceptance completes.
- Other older sources must follow their existing supported upgrade/recovery paths. Acceptance of 1.2.41→1.2.42 does not establish direct migration from arbitrary older versions. Unknown builds, unfinished transactions, rescued/renamed plans or restored factory startup entries need separate review. Old 1.2.38 remains withdrawn.
- **Pixel Shift 1.2.5-rc13 requires the matched 1.2.42 release set.** Do not install RC13 independently over 1.2.41 or older runtimes. Fixed native storage-ABI paths may still contain `1.2.39`; that is distinct from the logical runtime version displayed by the manager. Do not rewrite those paths.
- If a disconnect, timeout, “Task needs verification” or hash mismatch occurs, stop repeatedly clicking Install and preserve the logs. Reconnect or reboot as instructed, read state again and use **Resume Interrupted Operation** (`恢复中断`). Do not let AI tooling, Phocus and another manager compete for the USB connection.

## Historical 1.2.42 validation limits

See the [1.2.42 release notes](docs/RELEASE_1.2.42_EN.md). One development camera completed the matched upgrade, manual reboot and one RAW+JPEG capture. The user confirmed playback, zoom and color/distortion appearance, and the six source frames were cleaned. A second consecutive capture, JPEG-only output, physical 1.2.42 uninstall/rollback and a new Mac build have not completed this round of acceptance.

## Authors

X2D2 in-camera filter author: [FarSails777](https://github.com/FarSails777). Manager, shared runtime, other MODs and repository distribution are maintained by Jimmy6Smiles. Third-party and OEM rights remain with their respective owners.
