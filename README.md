# Reyanmatic 路由器固件

预编译固件，下载见 **[Releases](../../releases)**。

## 镜像文件说明

### x86 / 64 位（软路由 / 虚拟机）

| 文件 | 用途 |
|---|---|
| `*-combined-efi.img` | 物理机 / 通用虚拟机（UEFI）。写入磁盘：`dd` / balenaEtcher / physdiskwrite |
| `*.qcow2` | Proxmox VE / KVM / QEMU 直接导入 |
| `*.vmdk` | VMware ESXi / Workstation |
| `*.vdi` | VirtualBox |

### NanoPi R2S（2027-01-02 起停止更新，仅保留旧版下载）

| 文件 | 用途 |
|---|---|
| `*-sysupgrade.img.gz` | 写入 TF 卡（balenaEtcher / `dd`），或已运行系统里 `sysupgrade` 升级 |

### NanoPi M5

使用正式版 `*nanopi-m5-squashfs-sysupgrade.img.gz` 写入 microSD 卡，写入前用 `M5.sha256` 核对文件。1 号口为 DHCP WAN，2 号口为 LAN。支持 AC200（RTL8822CS）。

## 首次启动

- M5 与旧版 R2S 使用相同的默认 LAN 地址。首次启动时请避免 WAN 与 LAN 位于同一网段。
- x86 管理地址：`http://192.168.8.198`（2026-10-20 之后编译的 OpenWrt 固件）
- 更早的固件（含 LEDE 版）管理地址为 `http://192.168.1.198`。
- 用户名 `root`，密码见交付说明。

## 免责声明

固件按"现状"提供，不附带任何担保；刷机有风险，请自行备份原固件与数据。
