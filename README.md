# MT798x ImmortalWrt Cloud Build (SAEnguine Patched)

基于 [hanwckf/immortalwrt-mt798x](https://github.com/hanwckf/immortalwrt-mt798x)（`openwrt-21.02` 分支）的 **MT798x 路由器（CMCC RAX3000M / Nokia EA0326GMP）** GitHub Actions 自动云编译仓库，包含联发科闭源 Wi-Fi 驱动 `mt_wifi 7.6.7.3` 的 **SAEnguine** 漏洞修复补丁（`022-fix-saenguine.patch` + `023-fix-saenguine-2.patch`）。

> **安全跟踪提醒**：上游 `openwrt-21.02` 的 `uhttpd` 修复已提交 [hanwckf/immortalwrt-mt798x#435](https://github.com/hanwckf/immortalwrt-mt798x/issues/435)，待上游合并后每周定时构建将自动重新编译发布；同时本仓库已主动屏蔽 21.02 存在 CVE-2025-54057 的 `ddns-scripts`。日常主力如需最新内核与安全维护，建议优先使用 OpenWrt 25.12 开源 `mt76` 分支仓库。

## 核心工程特性
- **全功能预装、默认关闭**：常用扩展插件全部预装，首次开机仅运行核心服务，避免内存占用与 HNAT/防火墙冲突，需要时在后台一键启用。
- **幂等升级与出厂还原**：新增 `/lib/upgrade/keep.d/custom-defaults`（保护 `/etc/adguardhome.yaml`）和 UCI 版本哨兵 `system.custom_defaults.version`，确保保留配置 `sysupgrade` 不覆盖用户修改，同时 `firstboot` 恢复出厂可 100% 还原默认配置。
- **德国/欧盟适配 + CI 门禁**：Wi-Fi 国家码统一为 `DE`（2.4G `HE20` + `noscan=0`，5G `HE160` 支持欧洲 DFS 信道）；`sing-box` 修正为纯静态 `musl` ARM64 二进制；CI 自动执行 SHA256 校验、`shellcheck`、`qemu-aarch64-static` 实跑冒烟及 SquashFS 体积/权限审计。

---

## CMCC RAX3000M（512MB RAM / 114MB UBI）默认配置

| 项目 | 默认值 |
| --- | --- |
| **管理地址** | `http://192.168.7.1`（用户名 `root`，默认无密码） |
| **主机名 / 语言 / 时区** | `RAX3000M` / `auto`（15 国语言包）/ `Europe/Berlin`（德国 NTP） |
| **2.4G / 5G Wi-Fi** | `rax3000m_2.4GHz`（`HE20`）/ `rax3000m_5GHz`（`HE160`），国家码 **`DE`**，`sae-mixed` |
| **Wi-Fi 默认密码** | `rax3000M-R`（可通过 GitHub Secret `WIFI_PASSWORD_RAX3000M` 覆盖） |
| **AdGuardHome 后台** | `http://192.168.7.1:3000`（默认启用，仅绑 LAN 口，DNS 仅绑 `127.0.0.1:5353`，`dnsmasq` `cachesize=0`；`GOMEMLIMIT=128MiB` + `procd respawn`；欧洲 DoH/DoT + NTP 冷启动逃生通道；默认开 `AdGuard DNS` + `HaGeZi Normal`，附带默认关闭的 `CHN: AdRules` 开关） |
| **AdGuardHome 账号 / 密码** | `adguard` / `adguard.AA1`（可通过 GitHub Secret `ADGUARD_PASSWORD` 覆盖） |
| **核心与预装可选组件（默认关闭）** | `kmod-mt_wifi 7.6.7.3` + `mtwifi-cfg` + `turboacc-mtk`（HNAT+WED）+ `zram-swap`；预装默认关闭：`sing-box`（最新稳定 `musl` 静态版）、原生 `WireGuard`、`ZeroTier`、`UPnP`、`Samba4` + USB、`MWAN3`、`Travelmate`、`Wi-Fi Schedule`、`Watchcat`（已清理默认 8.8.8.8 重启规则）、`nlbwmon`、`WoL`、`ttyd`、`SQM`、`TimeControl`、`eqos-mtk`、`autoreboot` |

---

## Nokia EA0326GMP（256MB RAM / 110MB UBI，无 USB）默认配置

| 项目 | 默认值 |
| --- | --- |
| **管理地址** | `http://192.168.8.1`（用户名 `root`，默认无密码） |
| **主机名 / 语言 / 时区** | `EA0326GMP` / `auto`（15 国语言包）/ `Europe/Berlin`（德国 NTP） |
| **2.4G / 5G Wi-Fi** | `ea0326gmp_2.4GHz`（`HE20`）/ `ea0326gmp_5GHz`（`HE160`），国家码 **`DE`**，`sae-mixed` |
| **Wi-Fi 默认密码** | `EA0326GMP-R`（可通过 GitHub Secret `WIFI_PASSWORD_EA0326GMP` 覆盖） |
| **中继稳定性优化** | 默认关闭 `turboacc` 的 MediaTek HNAT（并写入 `turboacc.global.set=1` 防升级重置）避免 `relayd` 无线中继断流；默认开启 `zram-swap` 保护 256MB 内存 |
| **预装但默认关闭（开机零额外内存占用）** | `relayd` + `luci-proto-relay`、`travelmate`、原生 `WireGuard`、`AdGuardHome`（预设 `192.168.8.1:3000` + `HaGeZi Light` + `GOMEMLIMIT=48MiB` + 可选中文规则开关）、`ZeroTier`、`UPnP`、`MWAN3`、`Wi-Fi Schedule`、`Watchcat`、`nlbwmon`、`WoL`、`ttyd`、`SQM`、`TimeControl`、`autoreboot`、`openssh-sftp-server` |

## 自动定时与可选 Secrets
- **每周一自动检测**：检测 `hanwckf/immortalwrt-mt798x`（`openwrt-21.02`）、`AdGuardHome`（最新 `v1.x` 稳定版）或 `sing-box`（最新稳定版）任一有更新即自动编译发布，无更新跳过。
- **可选 GitHub Secrets**（不配置则自动使用上表默认密码）：`WIFI_PASSWORD_RAX3000M`、`WIFI_PASSWORD_EA0326GMP`、`ADGUARD_PASSWORD`。
