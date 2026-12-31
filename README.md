# FerroOS 5.0.5（原生内置 MT7916 0-CPU 硬件 WOE）· 中兴 ZXHN G7615AV5 & G7611V2 移植版

[![Release v5.0.5-woe-g7615av5-g7611v2](https://img.shields.io/badge/release-v5.0.5--woe--g7615av5--g7611v2-2563eb)](https://github.com/fflimm/FerroOS-G7615AV5-G7611V2/releases/tag/v5.0.5-woe-g7615av5-g7611v2)
[![OpenWrt 25.12.6](https://img.shields.io/badge/OpenWrt-25.12.6-0f766e)](https://github.com/openwrt/openwrt)
[![Linux 7.3.10](https://img.shields.io/badge/Linux-7.3.10-334155)](https://github.com/Heroicus/ZWRT-G100S-17N3)
[![MT7916 0-CPU WOE](https://img.shields.io/badge/Wi--Fi-MT7916%200--CPU%20WOE-ea580c)](https://github.com/fxfall/ZWRT)
[![License GPL-2.0-only](https://img.shields.io/badge/license-GPL--2.0--only-64748b)](LICENSE)

**[下载最新 Release（v5.0.5-woe-g7615av5-g7611v2）](https://github.com/fflimm/FerroOS-G7615AV5-G7611V2/releases/tag/v5.0.5-woe-g7615av5-g7611v2)** · **[完整发布与刷机说明](docs/RELEASE_G7615AV5_G7611V2_WOE_ZH.md)** · **[G7615AV5 免拆机 Zero-TTL 文档](docs/G7615AV5_FERROOS_ZH.md)** · **[上游 G100 原版 README 归档](docs/UPSTREAM_G100_README_ZH.md)**

> [!IMPORTANT]
> **独立非商业声明**：本仓库是基于上游开源项目 **FerroOS / ZWRT** 进行的 **中兴 ZXHN G7615AV5 & G7611V2** 社区移植构建，仅供个人学习研究与自有设备自用，与中兴通讯（ZTE）、中兴微电子（Sanechips）及任何电信运营商均无隶属、授权或合作关系，**严禁任何形式的商业预刷、打包售卖、收费下载或有偿代刷**。

> [!WARNING]
> **严禁互刷**：`G7615AV5`（Product VID `104` / `0x68`，1×2.5G RTL8226B + 3×1G，双 BoB Combo PON，16 位移位寄存器面板 LED）与 `G7611V2`（Product VID `81` / `0x51`，4×1G，独立 GPIO LED）硬件与设备树不同，**必须严格按机型选择对应固件**。

---

## 原作者与开源致谢

本移植版与发布包基于以下优秀开源项目整合构建，版权及原始知识产权均归原作者所有（遵循 `GPL-2.0-only` 许可协议）：

| 模块 | 原作者 / 团队 | 上游仓库与说明 |
| --- | --- | --- |
| **FerroOS / ZWRT 主体固件与控制面** | **Heroicus** | https://github.com/Heroicus/ZWRT-G100S-17N3 — 提供 FerroOS `25.12.6 / 5.0.5`、ZX279133 `Linux 7.3.10` 内核适配、纯 Rust 控制面（`zte-core` / `ferro-apid`）、`ferro-web` 界面、NPU/PON 驱动及防砖体系 |
| **原生 MT7915 / MT7916 0-CPU 硬件 WOE 驱动** | **fxfall（Fall Fall）** | https://github.com/fxfall/ZWRT — 原补丁 `200-zte-mt7915-woe-0cpu-offload.patch`（commit `e8e63f4f`，*"zte, mt76: harden Wi-Fi WOE control plane, SMP affinity, storm shield & tiered slab"*）；本仓库适配移植为 `package/kernel/mt76/woe/patches/250-zte-mt7915-woe-0cpu-offload.patch` |
| **中兴光猫开启 Telnet 工具（`zteOnu.exe`）** | **thank243** | https://github.com/thank243/zteOnu — 提供中兴光猫开启 Telnet 开源 CLI 工具 `zteOnu.exe` 及工厂模式解锁协议参考 |
| **上游基础操作系统与驱动框架** | **OpenWrt** | https://github.com/openwrt/openwrt — `OpenWrt 25.12.6` 与 `mt76` 无线驱动基线 |

**本仓库移植与适配内容**：
- 新增 `G7615AV5` 与 `G7611V2` 设备树、镜像 profile、默认配置与 Zero-TTL 辅助工具（`transit.itb`、`mtd_write_strict_g7615av5`）；
- 原生集成 `fxfall/ZWRT@e8e63f4f` MT7916 0-CPU 硬件 WOE 补丁至两款机型默认内核模块（`mt7915e.ko`）；
- 优化 `G7615AV5` 面板 `green:wlan` 默认触发器（`phy0radio`）与广西移动 PON 表单精简折叠；
- 附带经脱敏整理的零依赖 Windows 开启 Telnet 网页工具包（内置 `thank243/zteOnu`）。

### 移植维护与贡献者

- **项目维护者**：**fflimm** — 硬件实机测试、`G7615AV5` / `G7611V2` 需求定制与仓库维护
- **AI 协作贡献**：**Antigravity（Google DeepMind）** — 协助完成 `G7615AV5` & `G7611V2` 设备树适配、MT7916 0-CPU WOE 补丁集成、Zero-TTL 免拆机过渡脚本与实机调试、构建校验、工具脱敏及发布文档整理

---

## 直接下载（Release `v5.0.5-woe-g7615av5-g7611v2`）

两套 `squashfs-sysupgrade.bin` 均已通过 **SquashFS 直接解包验证**：内部 `/lib/modules/7.3.10/mt7915e.ko`（`231,232 B`，SHA-256 `396cb14339577495cbff8e8223849cf6034bebe372f3a62ccc0bdb11fc3c9598`）确认包含 `zte_woe_en`（默认 `1`）及 `mt7915e ZTE WOE 0-CPU offload armed`。

### 1. ZXHN G7615AV5（已实机验证 · VID `104`）

| 文件名 | 大小 | SHA-256 | 说明 |
| --- | ---: | --- | --- |
| [ferroos-zte-zx279133-zte_g7615av5-squashfs-sysupgrade.bin](https://github.com/fflimm/FerroOS-G7615AV5-G7611V2/releases/download/v5.0.5-woe-g7615av5-g7611v2/ferroos-zte-zx279133-zte_g7615av5-squashfs-sysupgrade.bin) | `31,140,225 B` | `6ec65445bef08716eb1793f78d944281256384e9246952f919501570facfe5a7` | 完整刷机包（内置 WOE，kernel `9,779,292 B`） |
| [ferroos-zte-zx279133-zte_g7615av5-initramfs.itb](https://github.com/fflimm/FerroOS-G7615AV5-G7611V2/releases/download/v5.0.5-woe-g7615av5-g7611v2/ferroos-zte-zx279133-zte_g7615av5-initramfs.itb) | `28,848,244 B` | `7a157858d2bcfcb4df198165574b86538d8b60b979716883c6478d2520faf4d7` | 内存启动验证包（TTL TFTP 用） |
| [ferroos-zte-zx279133-zte_g7615av5-transit.itb](https://github.com/fflimm/FerroOS-G7615AV5-G7611V2/releases/download/v5.0.5-woe-g7615av5-g7611v2/ferroos-zte-zx279133-zte_g7615av5-transit.itb) | `11,774,384 B` | `9aea94734fa2590c1fc54edd996c1e2ee1d90459457613d3f527e2e4f19e95e2` | 免拆机 Zero-TTL 过渡引导包（无自动 UBI 挂载） |
| [mtd_write_strict_g7615av5](https://github.com/fflimm/FerroOS-G7615AV5-G7611V2/releases/download/v5.0.5-woe-g7615av5-g7611v2/mtd_write_strict_g7615av5) | `441,192 B` | `90c8d940cd176b55fa783b544d82ccde3ae8d6986f8363b1d2977171e38de1a1` | 静态链接 `mtd1+0x280000` 单块受限写工具 |
| [ferroos-zte-zx279133-zte_g7615av5.manifest](https://github.com/fflimm/FerroOS-G7615AV5-G7611V2/releases/download/v5.0.5-woe-g7615av5-g7611v2/ferroos-zte-zx279133-zte_g7615av5.manifest) | `11,320 B` | `5c5b5374344cdcb1456f8ca131de107f01e7eabe85610405762cd5d07d198e87` | 预装软件包清单 |
| [SHA256SUMS-g7615av5.txt](https://github.com/fflimm/FerroOS-G7615AV5-G7611V2/releases/download/v5.0.5-woe-g7615av5-g7611v2/SHA256SUMS-g7615av5.txt) | `551 B` | — | 校验文件 |

### 2. ZXHN G7611V2（VID `81` · 尚未实机验证）

| 文件名 | 大小 | SHA-256 | 说明 |
| --- | ---: | --- | --- |
| [ferroos-zte-zx279133-zte_g7611v2-squashfs-sysupgrade.bin](https://github.com/fflimm/FerroOS-G7615AV5-G7611V2/releases/download/v5.0.5-woe-g7615av5-g7611v2/ferroos-zte-zx279133-zte_g7611v2-squashfs-sysupgrade.bin) | `31,140,222 B` | `40f02b1d43461a3ab740235b5d91f100069e57a9522dc8ceb7dbe02f00fa08ef` | 完整刷机包（内置 WOE，kernel `9,778,228 B`） |
| [ferroos-zte-zx279133-zte_g7611v2-initramfs.itb](https://github.com/fflimm/FerroOS-G7615AV5-G7611V2/releases/download/v5.0.5-woe-g7615av5-g7611v2/ferroos-zte-zx279133-zte_g7611v2-initramfs.itb) | `28,842,448 B` | `9f4e451fac0cef455ce08576bdcc5ab278f4db73a1d982542aa3f606dcdd75c2` | 内存启动验证包（TTL TFTP 用） |
| [ferroos-zte-zx279133-zte_g7611v2.manifest](https://github.com/fflimm/FerroOS-G7615AV5-G7611V2/releases/download/v5.0.5-woe-g7615av5-g7611v2/ferroos-zte-zx279133-zte_g7611v2.manifest) | `11,285 B` | `89df9ddf728772b2bcb254061874c7aa46f4ada87e3aadcb824536305a927b60` | 预装软件包清单 |
| [SHA256SUMS-g7611v2.txt](https://github.com/fflimm/FerroOS-G7615AV5-G7611V2/releases/download/v5.0.5-woe-g7615av5-g7611v2/SHA256SUMS-g7611v2.txt) | `344 B` | — | 校验文件 |

### 3. 配套免拆机开启 Telnet 工具（Windows · 零依赖网页纯净版）

| 文件名 | 大小 | SHA-256 | 说明 |
| --- | ---: | --- | --- |
| [zte-telnet-tool-clean-win.zip](https://github.com/fflimm/FerroOS-G7615AV5-G7611V2/releases/download/v5.0.5-woe-g7615av5-g7611v2/zte-telnet-tool-clean-win.zip) | `3,309,816 B` | `7ab76e6f7bb1b48c5d6f8e90f9b9a181136f9d63039e26f5ce8479dbb4bc8439` | 需 Windows + **Node.js 18+**；解压后双击 `启动.bat` 打开 `http://127.0.0.1:8080`。内置上游 `thank243/zteOnu` 的 `tools/zteOnu.exe`、工厂模式探测/解锁与 Telnet 管理命令库；零第三方依赖、不装驱动、不外联 |

---

## 快速刷入概览

> 完整命令、校验与防砖步骤请务必先阅读 **[docs/RELEASE_G7615AV5_G7611V2_WOE_ZH.md](docs/RELEASE_G7615AV5_G7611V2_WOE_ZH.md)**。

### 闪存安全红线
- ZX279133 为 Secure Boot，**严禁擦写原厂 `u-boot` 本体、前 23 MiB 校准/参数区及末尾 1 MiB `bbt_reserved`**。
- 刷机前必须先通过 Telnet 或 3.3V USB-TTL 完整备份原厂 `u-boot-env` 与所有只读分区并校验 SHA-256。
- 仅推荐写入已实机验证闪存颗粒 `HYF2GQ4UAACAE`（`256B OOB`）；遇禾扬 `HYF2GQ4UTACAE`（`128B OOB`）请立即停在只读备份阶段。
- 本仓库构建采用独立签名密钥，与 `Heroicus/ZWRT-G100S-17N3` 官方线上 OTA / `g100s-kmods` 不通用，切勿混用官方 `kmod-*` 包。

### G7615AV5
- **已刷 FerroOS 直接升级**：上传 `ferroos-zte-zx279133-zte_g7615av5-squashfs-sysupgrade.bin` 至 `/tmp/`，校验 SHA-256 后执行 `sysupgrade --test` 与 `sysupgrade`。
- **原厂免拆机 Zero-TTL 直刷**：使用 `zte-telnet-tool-clean-win.zip` 开启原厂 Telnet → 核验闪存颗粒并整片备份 → 写入 `transit.itb` 并用 `mtd_write_strict_g7615av5` 写入一次性自撤防 `u-boot-env` → 在内存过渡系统中落盘正式系统（详见 [docs/G7615AV5_FERROOS_ZH.md](docs/G7615AV5_FERROOS_ZH.md)）。

### G7611V2（尚未实机验证）
- 首次刷入请务必准备 **3.3V USB-TTL（`115200 8N1`，严禁接 VCC）**，通过 U-Boot TFTP 内存试启 `ferroos-zte-zx279133-zte_g7611v2-initramfs.itb` 并完整备份分区确认颗粒兼容后再落盘（详见 [docs/RELEASE_G7615AV5_G7611V2_WOE_ZH.md](docs/RELEASE_G7615AV5_G7611V2_WOE_ZH.md#g7611v2-刷入方法)）。

### 刷入后核验 MT7916 0-CPU WOE
```sh
cat /sys/module/mt7915e/parameters/zte_woe_en
# 预期输出：Y
dmesg | grep -i 'woe' | head -n 20
# 预期可见：mt7915e ZTE WOE 0-CPU offload armed ...
```

---

## 文档导航

- **[docs/RELEASE_G7615AV5_G7611V2_WOE_ZH.md](docs/RELEASE_G7615AV5_G7611V2_WOE_ZH.md)** — 本次发布完整刷机教程、校验清单与原作者致谢
- **[docs/G7615AV5_FERROOS_ZH.md](docs/G7615AV5_FERROOS_ZH.md)** — G7615AV5 免拆机 Zero-TTL 原理与脚本说明
- **[docs/UPSTREAM_G100_README_ZH.md](docs/UPSTREAM_G100_README_ZH.md)** — 上游 `Heroicus/ZWRT-G100S-17N3` FerroOS v5.0.5 原版 README 完整归档（G100 系列特性说明与 FAQ）
- **[docs/FAQ_TROUBLESHOOTING_ZH.md](docs/FAQ_TROUBLESHOOTING_ZH.md)** — 上游常见问题与排障速查
