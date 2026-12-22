# MT798x ImmortalWrt Cloud Build (SAEnguine Patched)

基于 [hanwckf/immortalwrt-mt798x](https://github.com/hanwckf/immortalwrt-mt798x)（`openwrt-21.02` 分支）的 **MT798x 路由器（CMCC RAX3000M / Nokia EA0326GMP）** GitHub Actions 自动云编译仓库，已包含联发科闭源 Wi-Fi 驱动 `mt_wifi 7.6.7.3` 的 **SAEnguine** 漏洞修复补丁（`022-fix-saenguine.patch` + `023-fix-saenguine-2.patch`）。

## CMCC RAX3000M 默认配置（全新刷机 / 恢复出厂后生效）

| 项目 | 默认值 |
| --- | --- |
| **管理地址** | `http://192.168.7.1`（用户名 `root`，默认无密码） |
| **主机名** | `RAX3000M` |
| **系统语言** | 自动（`auto`，跟随浏览器语言；内置英/中/日/韩/德/法/意/西/荷/波/俄/乌/葡/越/土） |
| **系统时区** | 德国（`Europe/Berlin`，`CET-1CEST,M3.5.0,M10.5.0/3`） |
| **2.4G Wi-Fi** | SSID：`rax3000m_2.4GHz`（`HE40`，WPA2/WPA3 混合 `sae-mixed`） |
| **5G Wi-Fi** | SSID：`rax3000m_5GHz`（`HE160`，WPA2/WPA3 混合 `sae-mixed`） |
| **Wi-Fi 默认密码** | `rax3000M-R` |
| **AdGuardHome 后台** | `http://192.168.7.1:3000`（已默认启用，DNS 监听 `5353`，`dnsmasq` 已自动转发） |
| **AdGuardHome 默认账号 / 密码** | `adguard` / `adguard.AA1` |

> **保留配置升级说明**：使用 `sysupgrade` 勾选「保留配置」从同分支固件升级时，初始化脚本会保留你现有的 Wi-Fi 密码、无线中继、`AdGuardHome` 配置及 `homevpn` 隧道配置，不会覆盖；时区和语言会同步更新为德国时区与自动语言。刷机后建议按需修改默认密码。

## 内置组件与插件
- **目标设备**：`mediatek/mt7981` — `cmcc_rax3000m`（CMCC RAX3000M NAND，114MB UBI）
- **无线与硬件加速**：`kmod-mt_wifi` 7.6.7.3（含 SAEnguine 修复）+ `luci-app-mtwifi-cfg` + `luci-app-turboacc-mtk`（MediaTek HNAT + WED/WARP）
- **原生内核 WireGuard**：`kmod-wireguard` + `wireguard-tools` + `luci-proto-wireguard` + `luci-app-wireguard`
- **AdGuardHome**：内置 `/usr/bin/AdGuardHome`（`v0.107.78` 静态 `linux/arm64`）、`/etc/init.d/adguardhome`、`99-adguardhome-filters` 热插拔过滤列表刷新脚本及默认配置模板
- **sing-box**：内置 `/usr/bin/sing-box`（`1.13.14` 静态 `linux/arm64`）+ `kmod-tun` + `ip-full`
- **常用插件**：`luci-theme-argon`、`luci-app-upnp`、`luci-app-samba4` + USB 驱动、`luci-app-eqos-mtk`、`luci-app-mwan3`、`luci-app-autoreboot`、`openssh-sftp-server`、`curl`、`nano`、`tcpdump`

## 自动定时与手动云编译
在 GitHub 页面 **Actions** 中分别提供了两个独立工作流，**每周一凌晨自动检测上游更新（`hanwckf/immortalwrt-mt798x` 有新提交才触发编译，无更新则自动跳过不刷屏）**，也可以随时手动点 **Run workflow** 立即编译。编译完成后固件（`sysupgrade.bin`、`factory.bin`、`sha256sums`）会自动上传至 **Artifacts** 和 **Releases**：

1. **`Build RAX3000M ImmortalWrt`**（每周一 `02:00 UTC` / 德国时间 `03:00` 或 `04:00` 检测；`cmcc_rax3000m` 完整版，含上述默认配置、WireGuard、AdGuardHome、sing-box 与全部已选插件）
2. **`Build Nokia EA0326GMP Minimal Repeater`**（每周一 `02:15 UTC` / 德国时间 `03:15` 或 `04:15` 检测；`nokia_ea0326gmp` 精简无线中继版，含 SAEnguine 补丁、`mt_wifi` + `mtwifi-cfg`、`relayd` / `luci-proto-relay`、`turboacc-mtk`、`argon`）

### Nokia EA0326GMP 默认配置（全新刷机 / 恢复出厂后生效）

| 项目 | 默认值 |
| --- | --- |
| **管理地址** | `http://192.168.8.1`（用户名 `root`，默认无密码） |
| **主机名** | `EA0326GMP` |
| **系统语言** | 自动（`auto`，跟随浏览器语言；内置英/中/日/韩/德/法/意/西/荷/波/俄/乌/葡/越/土） |
| **系统时区** | 德国（`Europe/Berlin`，`CET-1CEST,M3.5.0,M10.5.0/3`） |
| **2.4G Wi-Fi** | SSID：`ea0326gmp_2.4GHz`（`HE40`，WPA2/WPA3 混合 `sae-mixed`） |
| **5G Wi-Fi** | SSID：`ea0326gmp_5GHz`（`HE160`，WPA2/WPA3 混合 `sae-mixed`） |
| **Wi-Fi 默认密码** | `EA0326GMP-R` |
