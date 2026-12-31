# FerroOS 5.0.5（原生内置 MT7916 0-CPU 硬件 WOE）— 中兴 ZXHN G7615AV5 & G7611V2 全量固件发布说明

> [!IMPORTANT]
> **严禁互刷**：`G7615AV5`（Product VID `104` / `0x68`，1×2.5G RTL8226B + 3×1G，双 BoB Combo PON，16 位移位寄存器面板 LED）与 `G7611V2`（Product VID `81` / `0x51`，4×1G，独立 GPIO LED）硬件与设备树不同，**必须严格按机型选择对应固件**。

---

## 原作者与开源致谢

本发布版本基于以下优秀开源项目进行机型移植与整合构建，版权及原始知识产权均归原作者所有（遵循 `GPL-2.0-only` 许可协议）：

| 模块 | 原作者 / 团队 | 上游仓库与说明 |
| --- | --- | --- |
| **FerroOS / ZWRT 主体固件与控制面** | **Heroicus** | https://github.com/Heroicus/ZWRT-G100S-17N3 — 提供 FerroOS `25.12.6 / 5.0.5`、ZX279133 `Linux 7.3.10` 内核适配、纯 Rust 控制面（`zte-core` / `ferro-apid`）、`ferro-web` 界面、NPU/PON 驱动及防砖体系 |
| **原生 MT7915 / MT7916 0-CPU 硬件 WOE 驱动** | **fxfall（Fall Fall）** | https://github.com/fxfall/ZWRT — 原补丁 `200-zte-mt7915-woe-0cpu-offload.patch`（commit `e8e63f4f`，*"zte, mt76: harden Wi-Fi WOE control plane, SMP affinity, storm shield & tiered slab"*）；本仓库适配移植为 `package/kernel/mt76/woe/patches/250-zte-mt7915-woe-0cpu-offload.patch`，实现 MT7916 Wi-Fi 6 0-CPU 硬件卸载 |
| **上游基础操作系统与驱动框架** | **OpenWrt** | https://github.com/openwrt/openwrt — `OpenWrt 25.12.6` 与 `mt76` 无线驱动基线 |
| **中兴光猫开启 Telnet 工具（`zteOnu.exe`）** | **thank243** | https://github.com/thank243/zteOnu — 提供中兴光猫开启 Telnet 开源 CLI 工具 `zteOnu.exe` 及工厂模式解锁协议参考 |

**本仓库移植与适配内容**：
- 新增 `G7615AV5` 与 `G7611V2` 设备树、镜像 profile、默认配置与 Zero-TTL 辅助工具（`transit.itb`、`mtd_write_strict_g7615av5`）；
- 集成 `fxfall/ZWRT@e8e63f4f` MT7916 0-CPU 硬件 WOE 补丁至两款机型默认内核模块（`mt7915e.ko`）；
- 优化 `G7615AV5` 面板 `green:wlan` 默认触发器（`phy0radio`）与广西移动 PON 表单精简折叠。

### 移植维护与贡献者

- **项目维护者**：**fflimm** — 硬件实机测试、`G7615AV5` / `G7611V2` 需求定制与仓库维护
- **AI 协作贡献**：**Antigravity（Google DeepMind）** — 协助完成 `G7615AV5` & `G7611V2` 设备树适配、MT7916 0-CPU WOE 补丁集成、Zero-TTL 免拆机过渡脚本与实机调试、构建校验、工具脱敏及发布文档整理

---

## 本次发布文件与 SHA-256 校验表

两套 `squashfs-sysupgrade.bin` 均已通过 **SquashFS 直接解包验证**：内部 `/lib/modules/7.3.10/mt7915e.ko`（`231,232 B`，SHA-256 `396cb14339577495cbff8e8223849cf6034bebe372f3a62ccc0bdb11fc3c9598`）确认包含 `zte_woe_en`（默认 `1`）及 `mt7915e ZTE WOE 0-CPU offload armed`。

### 1. ZXHN G7615AV5（已实机验证 · VID `104`）

| 文件名 | 大小 | SHA-256 | 说明 |
| --- | ---: | --- | --- |
| `ferroos-zte-zx279133-zte_g7615av5-squashfs-sysupgrade.bin` | `31,140,225 B` | `6ec65445bef08716eb1793f78d944281256384e9246952f919501570facfe5a7` | 完整刷机包（内置 WOE，kernel `9,779,292 B`） |
| `ferroos-zte-zx279133-zte_g7615av5-initramfs.itb` | `28,848,244 B` | `7a157858d2bcfcb4df198165574b86538d8b60b979716883c6478d2520faf4d7` | 内存启动验证包（TTL TFTP 用） |
| `ferroos-zte-zx279133-zte_g7615av5-transit.itb` | `11,774,384 B` | `9aea94734fa2590c1fc54edd996c1e2ee1d90459457613d3f527e2e4f19e95e2` | 免拆机 Zero-TTL 过渡引导包（无自动 UBI 挂载） |
| `mtd_write_strict_g7615av5` | `441,192 B` | `90c8d940cd176b55fa783b544d82ccde3ae8d6986f8363b1d2977171e38de1a1` | 静态链接 `mtd1+0x280000` 单块受限写工具 |
| `ferroos-zte-zx279133-zte_g7615av5.manifest` | `11,320 B` | `5c5b5374344cdcb1456f8ca131de107f01e7eabe85610405762cd5d07d198e87` | 预装软件包清单 |
| `SHA256SUMS-g7615av5.txt` | `551 B` | — | 校验文件 |

### 2. ZXHN G7611V2（VID `81` · 尚未实机验证）

| 文件名 | 大小 | SHA-256 | 说明 |
| --- | ---: | --- | --- |
| `ferroos-zte-zx279133-zte_g7611v2-squashfs-sysupgrade.bin` | `31,140,222 B` | `40f02b1d43461a3ab740235b5d91f100069e57a9522dc8ceb7dbe02f00fa08ef` | 完整刷机包（内置 WOE，kernel `9,778,228 B`） |
| `ferroos-zte-zx279133-zte_g7611v2-initramfs.itb` | `28,842,448 B` | `9f4e451fac0cef455ce08576bdcc5ab278f4db73a1d982542aa3f606dcdd75c2` | 内存启动验证包（TTL TFTP 用） |
| `ferroos-zte-zx279133-zte_g7611v2.manifest` | `11,285 B` | `89df9ddf728772b2bcb254061874c7aa46f4ada87e3aadcb824536305a927b60` | 预装软件包清单 |
| `SHA256SUMS-g7611v2.txt` | `344 B` | — | 校验文件 |

### 3. 配套免拆机开启 Telnet 工具（Windows · 零依赖网页纯净版）

| 文件名 | 大小 | SHA-256 | 说明 |
| --- | ---: | --- | --- |
| `zte-telnet-tool-clean-win.zip` | `3,309,816 B` | `7ab76e6f7bb1b48c5d6f8e90f9b9a181136f9d63039e26f5ce8479dbb4bc8439` | 需 Windows + **Node.js 18+**；解压后双击 `启动.bat` 打开 `http://127.0.0.1:8080`。内置上游 `thank243/zteOnu` 的 `tools/zteOnu.exe`、工厂模式探测/解锁与 Telnet 管理命令库；零第三方依赖、不装驱动、不外联（已剔除本地日志与个人配置） |

---

## 闪存安全红线（两款机型通用）

- ZX279133 为 Secure Boot，**严禁擦写原厂 `u-boot` 本体、前 23 MiB 校准/参数区（`others`、`parameter tags`、`wlan`、`usercfg`、`middle`）及末尾 1 MiB `bbt_reserved`**。
- 刷机前必须先通过 Telnet 或 3.3V USB-TTL 完整备份原厂 `u-boot-env` 与所有只读分区（建议整片备份）并校验 SHA-256。
- 遇到未验证的 NAND 颗粒（例如禾扬 `HYF2GQ4UTACAE` 128B OOB）请立即停止在只读备份阶段，切勿写入。已实机验证颗粒：`HYF2GQ4UAACAE`（256B OOB）。
- 本地构建采用独立签名密钥，与 `Heroicus/ZWRT-G100S-17N3` 官方线上 OTA / `g100s-kmods` 签名源不通用，切勿混用官方 `kmod-*` 包。

---

## G7615AV5 刷入方法

### 方式一：已刷 FerroOS 的 G7615AV5 直接升级（推荐）

将 `ferroos-zte-zx279133-zte_g7615av5-squashfs-sysupgrade.bin` 与 `SHA256SUMS-g7615av5.txt` 上传至路由器 `/tmp/` 后执行：

```sh
cd /tmp
sha256sum ferroos-zte-zx279133-zte_g7615av5-squashfs-sysupgrade.bin
sysupgrade --test /tmp/ferroos-zte-zx279133-zte_g7615av5-squashfs-sysupgrade.bin
# 保留配置升级（如跨大版本或想纯净初始化请改为 -n）
sysupgrade /tmp/ferroos-zte-zx279133-zte_g7615av5-squashfs-sysupgrade.bin
```

### 方式二：原厂系统免拆机 Zero-TTL 直刷

> 详细原理与脚本源码见仓库 `docs/G7615AV5_FERROOS_ZH.md`、`tools/g7615av5/build-transit-itb.sh`、`tools/g7615av5/mtd_write_strict_g7615av5.c`。

1. **开启原厂 Telnet**（可下载本 Release 附件 **`zte-telnet-tool-clean-win.zip`**，解压后双击 `启动.bat` 在 `http://127.0.0.1:8080` 内置调用 `zteOnu` 或 5 步工厂模式解锁开启）并登录，核对：
   - `cat /proc/capability/flashtype`（确认已验证颗粒 `HYF2GQ4UAACAE`，`256B OOB`）
   - `cat /proc/mtd` 与 `cat /proc/cmdline`（确认当前启动槽位）
2. **只读整片备份**：使用 `mtd_debug read` + `tftp -p` 备份 `mtd1..mtd11` 及 `env_stock.bin`（`mtd1 + 0x280000`）到电脑并记录 SHA-256。
3. **写入过渡内核至空闲槽并配置一次性自撤防引导**：
   - 将 `ferroos-zte-zx279133-zte_g7615av5-transit.itb`（`≤ 15 MiB`）写入空闲 `kernel` 槽（如 `0x01700000`）；
   - 使用 `mtd_write_strict_g7615av5`（硬锁仅允许写 `mtd1 + 0x280000` 单块）写入一次性自撤防 `u-boot-env` 镜像，重启进入纯内存过渡系统（`transit.itb` 不自动挂载 UBI）。
4. **落盘正式系统**：在内存过渡系统中确认 `dmesg` 无 NAND/ECC 异常后，写入正式 `kernel`（`0x01700000`），`ubiformat /dev/mtd<ubi>`，使用 `fw_setenv` 设定正式引导命令并执行 `sysupgrade -n /tmp/ferroos-zte-zx279133-zte_g7615av5-squashfs-sysupgrade.bin`。

### 方式三：3.3V USB-TTL 串口内存引导

接线 `TX/RX/GND`（**严禁接 VCC**），波特率 `115200 8N1`，中断进 U-Boot 后先执行 `printenv` 完整备份：

```text
tftpboot 0x88000000 ferroos-zte-zx279133-zte_g7615av5-initramfs.itb
bootm 0x88000000#config-1
```

---

## G7611V2 刷入方法

> [!WARNING]
> **G7611V2 尚未经过实机验证**。首次刷机请务必准备 **3.3V USB-TTL（115200 8N1）**，先纯内存引导备份并保存串口日志。

### 方式一：已刷 FerroOS 的 G7611V2 直接升级

```sh
cd /tmp
sha256sum ferroos-zte-zx279133-zte_g7611v2-squashfs-sysupgrade.bin
sysupgrade --test /tmp/ferroos-zte-zx279133-zte_g7611v2-squashfs-sysupgrade.bin
sysupgrade -n /tmp/ferroos-zte-zx279133-zte_g7611v2-squashfs-sysupgrade.bin
```

### 方式二：原厂 G7611V2 首次刷入（TTL 串口 TFTP 内存试启 → 落盘）

1. 拆机接 3.3V USB-TTL（`TX/RX/GND`，**严禁接 VCC**，`115200 8N1`），上电中断进入原厂 U-Boot，先执行 **`printenv` 完整备份**（重点记录 `bootcmd`、`mtdparts`、`ipaddr`、`serverip`）。
2. 电脑网线接 LAN 口，按 `serverip` 设置静态 IP（通常 `192.168.1.100/24`），TFTP 目录放入 `ferroos-zte-zx279133-zte_g7611v2-initramfs.itb`，执行（**切勿 `saveenv`**）：
   ```text
   tftpboot 0x88000000 ferroos-zte-zx279133-zte_g7611v2-initramfs.itb
   bootm 0x88000000#config-1
   ```
3. 进入内存系统后核验闪存颗粒与分区，**全量备份前 23 MiB 只读区与 OEM 分区**回电脑并校验 SHA-256：
   ```sh
   cat /proc/device-tree/compatible; echo
   cat /proc/mtd
   dmesg | grep -iE 'nand|mtd|ecc|bad'
   ip -br link
   ls -l /dev/i2c-* /sys/bus/i2c/devices/i2c-*/of_node
   ```
4. 确认闪存颗粒兼容且备份完整后，二选一落盘：
   - **方案 A（推荐）**：配合社区 `czghzh/BootWeb`（仅占 `middle` 分区 `0x01100000`，保留原厂签名 `u-boot` 与网页救砖），随后刷入 `ferroos-zte-zx279133-zte_g7611v2-squashfs-sysupgrade.bin`；
   - **方案 B**：参照 `docs/INSTALL_GUIDE_ZH.md` 先设置**一次性自撤防 `bootcmd`** 验证原厂 U-Boot 能读取 `0x1700000` 裸 FIT 内核后，再正式写入 `kernel`（`≤ 15 MiB`）+ `ubi`（`216 MiB`）。

---

## 刷入后核验（确认 MT7916 0-CPU WOE 生效）

SSH 登录路由器（默认管理地址 `http://192.168.1.1/`）执行：

```sh
cat /etc/openwrt_release
cat /sys/module/mt7915e/parameters/zte_woe_en
# 预期输出：Y
dmesg | grep -i 'woe' | head -n 20
# 预期可见：mt7915e ZTE WOE 0-CPU offload armed ...
cat /sys/kernel/debug/npu/woe 2>/dev/null || true
```

如无线测速前发现带宽被默认限速影响，可在后台或 SSH 关闭 `sqm-npu` 限速器后再测。
