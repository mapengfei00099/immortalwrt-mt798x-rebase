# ImmortalWrt - MT798x

## 本 Fork：AX6000 110M 定时构建

### 固件下载列表

仅显示最近一次已成功发布且包含 sysupgrade 镜像的记录，时间为北京时间。编译发布后自动刷新。

<!-- firmware-downloads:start -->

| 发布时间（北京时间） | 固件 | 下载 |
| --- | --- | --- |
| 2026-12-24 18:23:05 | AX6000 110M MTK compact 25.12 | [sysupgrade](https://github.com/mapengfei00099/immortalwrt-mt798x-rebase/releases/download/ax6000-mtk-25.12-f047042d4ffa-e2595cad087c/immortalwrt-mediatek-filogic-xiaomi_redmi-router-ax6000-mtkuboot-squashfs-sysupgrade.bin) |

<!-- firmware-downloads:end -->

每周五北京时间 **01:00** 自动同步上游 `25.12`，有尚未成功发布的源码或构建配置时编译厂商无线驱动精简版，并发布 Release。

默认管理分支为`25.12` 完整说明见 [自动构建说明](build-config/README.md)。

```
This repository is worked on ImmortalWrt with MTK OpenWrt Feeds patches imported.
```

## Commit Cutoff Revisions

### ImmortalWrt: [8ad73ba](https://github.com/immortalwrt/immortalwrt/commit/8ad73ba681cad9344e94cd4ca2093d681fe28471)

```
projectsmirrors: drop dead kernel mirror

Signed-off-by: Tianling Shen <cnsztl@immortalwrt.org>
(cherry picked from commit 6e4641e185d08dc48298c32157fbcb12aa831d08)
```

### MTK OpenWrt Feeds: [dc15e8a](https://github.com/mediatek/mtk-openwrt-feeds/commit/dc15e8aadeace4d739cade5d11907559b9bb1bcc)

```
[kernel-6.12][common][eth/ppe][Fix build warnings and errors for 32-bit and config compatibility]

[Description]
Fix build warnings and errors for 32-bit and config compatibility.
 - Fix build error without CONFIG_XFRM.
 - Fix 64-bit division by using div64_u64().
 - Fix printf format warning by casting addr to unsigned long long.
 - Guard usxgmii debugfs entry with CONFIG_PCS_MTK_USXGMII.

[Root Cause]
N/A

[Solution]
N/A

[How to Verify]
N/A

[Info to Customer]
N/A


Change-Id: I97a527f70bd320612c211206602e622fc6cf6fff
```

### l1parser: [081bb31](https://github.com/chasey-dev/l1parser/commit/081bb31211efc74594d25bfd1bb5811f3408a205)

```
feat(ucode): add get all device map support
```
## About External Devices HNAT
> [!WARNING]
> Current HNAT support for external devices is basic and lack of complete test for various types. Please use with caution.

> [!IMPORTANT]
> Please keep interface `rxppd` in your bridge device (e.g. `br-lan`) while using external device HNAT.

### Support Matrix:
|               |  Ext as WAN   | Ext as LAN                |
|   :----:      |   :----:      | :----:                    |
|  **Ethernet** |      ✔️       |   ❌                     |
| **AP/ApCli**  |      ✔️       |   ⚠️(**Untested**)       |

## Acknowledgements
HNAT support for external devices is adapted from [Padavanonly's repo](https://github.com/padavanonly/immortalwrt-mt798x-6.6).
