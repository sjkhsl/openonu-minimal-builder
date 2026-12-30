# OpenONU 精简版自动化编译（F7005MV3 / F7005TV3 / XG-040G-MD）

本仓库基于上游 [OpenONU/OpenONU](https://github.com/OpenONU/OpenONU)（Linux 7.4 内核），通过 GitHub Actions 自动化编译**仅保留光猫基础功能与完整 IPTV 功能**的精简版 OpenWrt 固件，不内置透明代理、VPN、NAS 等多余组件。

## 支持机型

| 品牌 | 机型 | 硬件平台 | 编译 Profile | 硬件版本 | 固件产物 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **中兴 ZTE** | ZXHN F7005MV3 | ZTE ZX279133 | `zte_f7005mv3` | 原厂未改机（1×2.5G + 3×GE） | `*-squashfs-sysupgrade.bin`、`*-initramfs.itb` |
| **中兴 ZTE** | ZXHN F7005TV3 | ZTE ZX279133 | `zte_f7005tv3` | 原厂未改机（1×2.5G + 3×GE） | `*-squashfs-sysupgrade.bin`、`*-initramfs.itb` |
| **诺基亚 Nokia** | XG-040G-MD | Airoha AN7581 | `nokia_xg-040g-md-ubi` | 原厂未改机 UBI 版（1×2.5G + 3×GE） | `*-squashfs-sysupgrade.itb`、`*-initramfs-recovery.itb` |

## 功能清单

### 已保留（光猫基础 + IPTV）
- **光猫核心**：原生 XPON / GPON / XG-PON / 10G-EPON 协议栈与 LuCI 管理界面（`luci-app-zte-pon` / `luci-app-pon` + `luci-app-airoha-npu`）。
- **硬件转发加速**：ZTE NPU 硬件卸载 / Airoha L2B 桥接与 PPE 硬件流表卸载 + FullCone NAT + `firewall4`。
- **完整 IPTV 能力（均支持机顶盒桥接、组播播放、组播转单播）**：
  - **F7005MV3 / F7005TV3**：内置 ZTE 原生 `luci-app-zte-iptv`（一站式包含 L2 桥接、`zte-iptv-omcproxy` 组播代理、`zte-iptv-msd` 组播转单播 Hub）。
  - **XG-040G-MD**：内置 `luci-app-iptv`（L2 桥接 / 双 VLAN / IGMP VLAN 隔离）+ `omcproxy`（组播代理）+ 轻量 `udpxy` / `luci-app-udpxy`（组播转单播）。
- **Web 管理与基础工具**：LuCI HTTPS + 简体中文 + OpenONU 主题、`dnsmasq-full`、`mtd` / `ubi-utils` / `nand-utils` / `i2c-tools` / `ethtool` / `ip-full` / `ip-bridge`。

### 已精简移除
- 透明代理与规则库：`dae`、`honk`、`v2ray-geoip`、`v2ray-geosite` 及内核 BTF 调试符号
- VPN / 内网穿透：`tailscale`、`wireguard`
- NAS / USB 存储：`samba4`、`wsdd2`、`hd-idle`、`kmod-usb-storage` 及各类文件系统
- 其余非必需项：`sqm`、`upnp`、`ttyd`、`zte-audit`（行为审计）、Wi-Fi 驱动及 FTTR/Mesh 组件

## 如何触发编译

1. 打开本仓库的 **Actions** 页面，选择 **Build OpenONU Minimal Firmware (F7005MV3 / F7005TV3 / XG-040G-MD)**。
2. 点击 **Run workflow**：
   - `target`：可选择 `all`（三款全编）、`zte`（仅 F7005MV3 + F7005TV3）或 `an7581`（仅 XG-040G-MD）。
   - `openonu_ref`：默认 `main`（自动拉取上游最新代码），也可填上游指定 Tag 或 Commit SHA。
   - `publish_release`：勾选后编译完成自动在 **Releases** 页面生成带 `SHA256SUMS.txt` 的发布包。

## 配置文件说明

- [`configs/zte-f7005.config`](configs/zte-f7005.config)：中兴 F7005MV3 & F7005TV3 精简编译配置
- [`configs/an7581-xg040gmd.config`](configs/an7581-xg040gmd.config)：诺基亚贝尔 XG-040G-MD（标准未改机 UBI）精简编译配置
- [`.github/workflows/build-openonu-minimal.yml`](.github/workflows/build-openonu-minimal.yml)：GitHub Actions 自动化构建与 Release 发布工作流

## 刷机重要提醒

> [!CAUTION]
> 1. **原厂出厂固件首次刷机前，务必备份光模块校准与身份分区**：
>    - 中兴 F7005MV3 / F7005TV3：`parameter tags`、`wlan`、`usercfg`
>    - 诺基亚 XG-040G-MD：`factory`、`bosa`、`ri`、`reservearea`
> 2. **严禁跨平台、跨机型混刷固件**，刷前务必核对 `SHA256SUMS.txt`。
> 3. 本项目仅包含精简编译配置，固件源码版权归 [OpenONU/OpenONU](https://github.com/OpenONU/OpenONU) 及 OpenWrt 上游社区所有（GPL-2.0）。
