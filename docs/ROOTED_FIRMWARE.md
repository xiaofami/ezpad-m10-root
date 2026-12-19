# EZpad M10 完整 root 固件 / 救砖包

从 `xiaofami/ezpad-m10-root` 流程已 root 的 EZpad M10（序列号 MSQ2110000301615，Android 11 build 29540）上，通过 adb root 逐分区 `dd` 读出的完整固件集合。

## 文件

`EZpad_M10_rooted_20261219.tar.gz`（通过 Git LFS 存储）解压后为 `EZpad_M10_rooted_20261219/`，包含：

- 79 个分区镜像：除 `userdata` 外的全部 75 个具名分区，加 GPT 主备表和 eMMC boot0/boot1
- `boot_a.img` 为 Magisk 31.1 修补的 root boot，`boot_b.img` 为原厂 boot
- `partition.xml`（76 项，`size` 单位 MB，供 spd_dump `repartition` 使用）
- `partition_table.csv`、`MANIFEST.csv`、`SHA256SUMS`
- `restore_adb.sh`（系统内 root 回写）、`restore_raw.sh`（修 GPT/boot 区）、`flash_brom.sh`（BROM 整包刷写）

**不包含个人数据**：`userdata` 未备份，也不在任何脚本的默认写入范围内。

## 校验

所有 79 个镜像均做了设备端与本地 SHA-256 双重比对，全部一致；本地文件又按 `MANIFEST.csv` 重算一遍，无差异。

所有脚本通过语法检查；adb 写入链路用临时文件实测过。没有实际往任何分区写过，BROM 与 repartition 未实机执行。

## 用法概要

设备还能进系统且有 root：

```bash
tar xzf EZpad_M10_rooted_20261219.tar.gz
cd EZpad_M10_rooted_20261219
./restore_adb.sh
```

完全变砖：把原项目 `tools/工具包/spd_刷入用/` 的 spd_dump/FDL 放进 `tools/`，平板进下载模式后执行 `./flash_brom.sh`；分区表也坏了且确认 `partition.xml` 无误时加 `--repartition`。

更多细节见包内 `README.md`。固件含本机 `persist` / `prodnv` 校准数据，只适合还原到同一台设备。
