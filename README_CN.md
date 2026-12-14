# Hasselblad X2D II 扩展

[English](README.md) | 简体中文

由 Jimmy6Smiles 维护；本仓库用于发布说明和下载。[像素超频源码](https://github.com/Jimmy6Smiles/Hasselblad-X2DII-400MP-Source)单独公开，安装器源码在私有库维护。非哈苏官方项目。

**当前配套：X2D II 100C / 固件 1.3.18.1 / Windows 管理器与公共运行时 1.2.59 / 像素超频 1.2.5-rc16 / 多重曝光 0.1.2-rc47。** 机内滤镜 0.1.2-rc3、永不息屏 1.0.1 保留原载荷，不要混用其他运行时或固件配套。

## 本次更新

本次修复像素超频的长曝光等待预算、带符号快门值就绪检查，以及后台完成后仍长时间停在“正在清理原片”的界面问题。非活动的多重曝光界面现在会跳过无关的场景查找。一组仅 RAW 实拍的清理页面约三秒退出，后台实际删除原片用时 2.757 秒；界面修复不改变图像处理、色彩、镜头校正和文件写入算法。

Windows 管理器使用原生编译加固，排除安装器源码和生成工件，并使用项目既有 Ed25519 来源签名；相机运行资源保持已验证字节。下载与准确验证范围见[本次完整说明](docs/RELEASE_1.2.59_CN.md)。

本版只对**已验收的精确正式 1.2.43＋四个 MOD 组合**提供配套升级。若要增删、启用／停用 MOD 或卸载公共接口，先配套回退到 1.2.43，再用对应管理器及其支持的回退流程完成；不提供任意来源的一键新装／卸载。没有新版 Mac 包。

## 独立候选测试版：公共接口 1.2.60 Test3

**上方当前配套仍为 1.2.59。** Test3 是面向 **固件 1.3.18.1／Windows x86_64** 的 prerelease；构建于 **2026-12-02**，发布于 **2026-12-14**。本轮只有离线验证，相机安装、实际重启、四亿拍摄及 AF-C 跟焦仍待实机验收，没有新的 Mac 包。

| 候选下载 | 范围 |
|---|---|
| [签名 Windows Test3 完整包](https://github.com/Jimmy6Smiles/Hasselblad-X2DII-Extensions/releases/tag/runtime-1.2.60-upgrade159-preserve-mods-test3) | 公共接口 1.2.60；从已核验的 1.2.59 升级并保留原 MOD 集合 |

原厂固件仍为 1.3.18.1 时，这次升级**无需先卸载全部 MOD**。四亿和其他已登记 MOD 均保留，**不自动安装独立 AF-C**。`mods` 中的五个包只是可选项，不会自动安装。公共接口验收后，如需在四亿与独立 AF-C 之间切换，自行先卸载当前一项、重启验收，再安装另一项；两者保持互斥。

具体设置保留范围、恢复限制见 [Test3 说明](docs/RELEASE_1.2.60_TEST3_CN.md)及[升级步骤](INSTALL_UPGRADE_CN.md#test3原厂固件不变时只升级公共接口)。旧 Test2 未完成的替换事务须先使用原 Test2 包和电脑归档恢复／回退。

## 安装前请先读

目前尚未完全解决不同用户安装时出现的断线、失败和恢复问题。作者最近空闲时间有限，无法为每位用户单独远程排障。建议有能力借助 AI 阅读日志、核对状态和处理恢复的用户先尝试；怕麻烦、不想折腾的用户可以等待。AI 不能保证操作正确，不要让它跳过校验或盲目删除文件。

**更新相机原厂固件前，必须先卸载旧 MOD 和旧公共接口，重启验收，再检查 `/data` 与 `/system` 的旧组件、启动项和未完成事务。** 显示“未安装”或菜单消失不代表已清理干净，刷固件也不能代替卸载。检查失败或残留归属不明时先处理，不要继续刷机。

完整流程：[固件升级、残留核对和安装说明](INSTALL_UPGRADE_CN.md)。不删除照片，未知文件不能按名称批量清理。

## 最新测试版下载

| 下载 | 版本 |
|---|---|
| [签名 Windows 加固安装器＋公共接口＋四个配套 MOD](https://github.com/Jimmy6Smiles/Hasselblad-X2DII-Extensions/releases/tag/mod-manager-runtime-1.2.59-20261127) | 1.2.59 |
| [机内滤镜 45 款（完整包内）](https://github.com/Jimmy6Smiles/Hasselblad-X2DII-Extensions/releases/tag/mod-manager-runtime-1.2.59-20261127) | 0.1.2-rc3；载荷保持 |
| [像素超频 400 MP／AF-C（完整包内）](https://github.com/Jimmy6Smiles/Hasselblad-X2DII-Extensions/releases/tag/mod-manager-runtime-1.2.59-20261127) | 1.2.5-rc16 |
| [多重曝光（完整包内）](https://github.com/Jimmy6Smiles/Hasselblad-X2DII-Extensions/releases/tag/mod-manager-runtime-1.2.59-20261127) | 0.1.2-rc47 |
| [永不息屏（完整包内）](https://github.com/Jimmy6Smiles/Hasselblad-X2DII-Extensions/releases/tag/mod-manager-runtime-1.2.59-20261127) | 1.0.1；载荷保持 |
| [回退管理器 1.2.43](https://github.com/Jimmy6Smiles/Hasselblad-X2DII-Extensions/releases/tag/mod-manager-runtime-1.2.43-20261107) | 配套回退成功后使用；保留其自身回退材料 |
| [历史 Mac Apple Silicon Test17](https://github.com/Jimmy6Smiles/Hasselblad-X2DII-Extensions/releases/tag/mod-manager-runtime-1.2.39-fm.3-20261028) | 旧 1.2.39+fm.3，不适用于当前组合 |

完整解压并保留所有附件和 `rollback-mods`。公共接口由安装器管理，不作为独立 MOD。固定存储 ABI 的目录名可包含旧版本数字，不能自行改名。

在Release的Assets下载附件并核对SHA256SUMS.txt；GitHub自动生成的Source code不是安装器。旧版保留供对应环境恢复，已撤回的版本不重新发布。

## 功能及署名

实时取景时，长按 ⭕ 可打开滤镜快捷入口。使用多重曝光时，请先选好滤镜，再进入多重曝光模式；进入多重曝光后不能更改滤镜。

- 机内滤镜 45 款：作者 [FarSails777](https://github.com/FarSails777)。本仓库负责配套分发，不能将其原创署名归于分发者。
- 像素超频：六帧四亿 RAW／JPEG、辅助回放，包含 AF-C；不要重复安装旧独立 AF-C 包。四亿不支持 HEIF。
- 多重曝光：2–9 张；平均／叠加／亮部／暗部；累计取景蒙版与计数；所有图像／仅限结果；拍后退出／保持。支持 RAW、RAW＋JPEG、RAW＋HEIF、仅 HEIF，最终 HEIF 为10位。仅 RAW 使用内部 R＋J 兼容采集并自动清理内部 JPEG；仅 JPEG 暂不列为支持。零帧不落盘，成功后后台清理中间文件。
- 永不息屏：提供屏幕超时“永不息屏”选项，不等于取消全部电源管理。

管理器、公共运行时和其他 MOD 由 Jimmy6Smiles 维护。保留第三方权利与署名，详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 测试范围

离线测试和开发者单机实测不代表所有环境均兼容。请先备份照片，不用于无法重拍的重要场景；分享诊断前检查隐私。项目不自动上传诊断，也不自动拍照或重启。
