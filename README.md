# 红魔 8 Pro+（NX729J）GKI 5.15 内核 — SukiSU-Nova 35207-7 + SUSFS v2.4.0

在 GitHub Actions 上为 **Nubia RedMagic 8 Pro+（NX729J / SM8550 / kalama）** 构建内置
**SukiSU-Nova（versionCode 35207，UAPI 7）+ SUSFS v2.4.0 + KPM** 的 GKI `android13-5.15` 内核，并打包成 **AnyKernel3** 刷入包。

> 仅适配 **红魔 8 Pro+（NX729J）RedMagicOS 10.0.12 / Android 15 / 内核 5.15.167-android13-8** 这一基线；
> 其他机型、其他系统版本未验证。刷机有风险，先备份原厂 `boot`，自行承担后果。

## 已验证的产物

- CI 运行：<https://github.com/3117460197/nx729j-sukisu-nova-35207/actions/runs/52420401298>（`success`）
- 产物名：`NX729J-SukiSU-Nova-35207-7-SUSFS-AnyKernel3`（zip 内 `AK3_NX729J_SukiSU_Nova_35207-7_SUSFS_5.15.167.zip`，22,567,371 字节）
- AnyKernel3 包 SHA-256：`faeb38ca596301ac8f5198f0cc6c4c5daa7ad35a02fa5e519e10b7506c9a6ea9`
- 内核版本串：`Linux version 5.15.167-android13-8-00001-g77c0c93ef67d ...`（4K 页，KMI generation 8）
- 构建日志：`SukiSU version: 35207 [v3.0.0-SukiSU-Nova-c776d8ab]`、`SukiSU: using SUSFS_INLINE_HOOK`、`KPM is enabled`、`SUSFS_VERSION: v2.4.0`
- **ABI/KMI 门禁：8375 / 8375 符号完全匹配，0 缺失、0 CRC 漂移**（对照 AOSP `android/abi_gki_aarch64.xml`）
- 镜像内 `susfs` 字符串 110 处；含 `susfs_add_sus_path`、`susfs_set_uname`、`susfs_show_version` 等符号
- 上述验证为 CI 编译/静态校验，**未在真机上验证开机**；请先解锁 bootloader 并备份。

## 设备基线（目标）

| 项目 | 值 |
| --- | --- |
| 机型 | NX729J（红魔 8 Pro+，SM8550 / kalama） |
| 系统 | RedMagicOS 10.0.12，Android 15，构建 `20260113.122818` |
| 原厂内核 | `5.15.167-android13-8-00017-gb1f32b310a30-ab12826353` |
| 分区布局 | `boot_a/b` = 纯 GKI v4（`os_version=0`，96 MiB）；`init_boot` / `vendor_boot` / `dtbo` 不动 |
| 管理器 | SukiSU-Nova v3.0.1，versionCode **35207**，UAPI **7** |
| 刷入对象 | 当前活动槽位的 **`boot`** 分区（AnyKernel3 zip） |

## 组件版本（全部固定）

| 组件 | 来源 | 固定版本 |
| --- | --- | --- |
| NX729J 构建工程 | `Only7rb-coder/android_kernel_nubia_NX729J_KernelSU-Next_SUSFS` | `ad09be34a5ca720b66a291a7fe534d2c937284bc` |
| GKI 内核源码 | `android.googlesource.com/kernel/common` | `android13-5.15-2024-11_r4`（`b1f32b310a30e5a1d9a433eb8386497beaae1c72`） |
| SukiSU-Nova | 官方 Gitea `shirkneko/SukiSU` 的 `builtin` 分支 | `c776d8abddc2e67a4cfed5f2b6acff0f6869ada1`（UAPI 7） |
| SUSFS | `simonpunk/susfs4ksu` `gki-android13-5.15` | `938c1b80d8e361e5d0a42fcb2c34bb1769c24aad`（v2.4.0）+ pershoot 两处 `fs/susfs.c` 共存修复 |
| SukiSU 内核侧版本码 | `kernel/kbuild-config/version.mk` | 固定 **35207**（`KSU_VERSION_FULL = v3.0.0-SukiSU-Nova-c776d8ab`） |

## 相对上游 NX729J 工程做的改动

1. `harness/scripts/build.sh`：把 KernelSU-Next + pershoot SUSFS 集成段替换为 **SukiSU-Nova 官方 `builtin`（UAPI 7）+ SUSFS v2.4.0** 集成：从官方 Gitea 克隆 `builtin` 分支并检出固定提交、链接 `drivers/kernelsu`；把 `kbuild-config/version.mk` 的 `KSU_VERSION` 固定为 `35207`、`KSU_VERSION_FULL` 固定为 `v3.0.0-SukiSU-Nova-c776d8ab`，禁用 `CURL_BIN` 远端查询；复制仓库内固化的 SUSFS 核心文件并应用 `50_add_susfs_in_gki-android13-5.15.patch`，保留 idmap / fdinfo / VMA / fanotify 等 5.15 兼容处理与 fsnotify 修复。
2. `harness/config/sukisu_nova.fragment`：开启 `CONFIG_KSU=y`、`CONFIG_KPM=y`，以及 `CONFIG_KSU_SUSFS_INLINE_HOOK`、`SUS_PATH`、`SUS_MOUNT`、`SUS_KSTAT`、`SPOOF_UNAME`、`ENABLE_LOG`、`HIDE_KSU_SUSFS_SYMBOLS`、`SPOOF_CMDLINE_OR_BOOTCONFIG`、`OPEN_REDIRECT`、`SUS_MAP`、`PRIORITY_UID_FILTER`。
3. `harness/patches/nova_selinux_hide_susfs_compat.py`：修复官方 `builtin` 与 SUSFS 补丁的兼容点——把 `ksu_selinux_hide_enabled` 从文件内 `static` 改为全局定义（arm64 副本改 `extern`，否则 vmlinux 链接失败）；把 `security/selinux/{hooks,selinuxfs}.c` 中 SUSFS 的 UID 门从 `>= 10000` 收窄为 `>= 10000 && < 90000`（避免拦截 Android isolated/WebView sandbox 导致崩溃/白屏）；让 `selinux_hide.h` 的 `ksu_add_shit_to_list()` 忽略 `TYPE_STATE`/`TYPE_ATTR`，避免把现有系统域加入隐藏类型表。
4. `harness/patches/nova_hide_sysfs_module.py`：隐藏内置 `kernelsu` 的 sysfs 模块目录（针对 Maple 的 `path_quorum_existence` 检测 `path_quorum_confirmed:/sys/module/kernelsu`）：
   - `kernel/feature/module_blacklist.c`：`module_param_cb(block_modules, ..., 0440)` → 权限 `0`（内核 `parse_args()` 不检查 `perm`，cmdline 的 `block_modules=` 仍生效；内核不再创建 `/sys/module/kernelsu`）；
   - `kernel/core/boot.c`：`kernelsu_init()` 末尾调用 `ksu_hide_sysfs_module_node()`，用 `kset_find_obj(module_kset, "kernelsu")` 找到残留 kobject 后 `kobject_del()` + `kobject_put()`（与 LKM 入口的 `kobject_del(&THIS_MODULE->mkobj.kobj)` 同理，built-in 没有 `THIS_MODULE`）。
   - 代价：`ksud` 读不到 `/sys/module/kernelsu/parameters/block_modules` 时只影响其“由 SukiSU 配置的屏蔽模块”调试明细；root/SUSFS/KPM 不受影响。
5. `harness/patches/harden_susfs_fsnotify.py`：保留上游对 `fs/susfs.c` 中 `fsnotify_mark` 生命周期与错误清理的修复（仅 SUSFS 部分）。
6. `harness/scripts/verify.sh`：后置校验要求 `CONFIG_KSU=y`、`CONFIG_KSU_SUSFS=y`，镜像内存在 `com.sukisu.nova`、`SukiSU-Nova`、`susfs` 字符串，并执行 ABI/KMI 零漂移门禁。
7. `harness/scripts/package.sh`：输出 `AK3_NX729J_SukiSU_Nova_35207-7_SUSFS_5.15.167.zip`，`build_info.txt` 写入 Nova `builtin` 与 SUSFS v2.4.0 信息；同时产出 `Image.gz`、AVB v4 `boot.img` 与 `SHA256SUMS.txt`。
8. `harness/anykernel3/anykernel.sh`：`kernel.string` 更新为 `NX729J Android 13-15 GKI 5.15 (SukiSU-Nova 35207-7 + SUSFS)`，保留上游的 `block=boot`、`is_slot_device=auto`、`patch_vbmeta_flag=auto`、5.15/KMI 检查与刷前备份原厂 boot 逻辑。

## 自行构建（GitHub Actions）

1. Fork 或使用本仓库；
2. 打开 **Actions → `Build NX729J SukiSU-Nova 35207-7 + SUSFS AnyKernel3` → Run workflow**（选 `main`）；
3. 完成后下载产物 `NX729J-SukiSU-Nova-35207-7-SUSFS-AnyKernel3`（zip 内包含 AnyKernel3 刷入包、`Image.gz`、`boot.img`、`SHA256SUMS.txt`、`build_metadata.env`、`built.config`、`build-reports/abi-gate.txt`）。

构建在 `ubuntu-latest` + 16 GB swap 上进行，耗时约 30–50 分钟；流程：装依赖 → 克隆固定 NX729J 工程 → 覆盖 `harness/` 脚本/补丁/片段 → 同步 AOSP GKI `android13-5.15-2024-11_r4` → 集成 SukiSU-Nova `builtin` + SUSFS 并打补丁 → 编译 → fragment 校验 → ABI/KMI 门禁 → 打包。

> 目录 `.github/workflows/build.yml` 是实际执行的工作流；`harness/.github/workflows/build.yml` 只是工作流源文件的副本，可忽略。

## 本地构建（Linux，≥ 60 GB 磁盘、≥ 16 GB 内存）

```bash
git clone https://github.com/Only7rb-coder/android_kernel_nubia_NX729J_KernelSU-Next_SUSFS.git kernel-src
cd kernel-src
git checkout ad09be34a5ca720b66a291a7fe534d2c937284bc
# 覆盖 harness 内容（见 .github/workflows/build.yml 的 cp 步骤），然后：
bash scripts/build.sh --device NX729J --patch-level 2024-11 --variant sukisu-nova-susfs \
  --ksu-commit c776d8abddc2e67a4cfed5f2b6acff0f6869ada1 --ksu-uapi-version 7 \
  --build-boot-img true --work-dir "$PWD/work" --out-dir "$PWD/dist"
```

依赖：`bc bison build-essential ccache curl flex git jq libelf-dev libssl-dev lz4 perl python3 zip`，以及网络访问 `github.com`、`android.googlesource.com`、`git.nya.shirkneko.top:20003`。

## 刷入与恢复（解锁 bootloader 后）

1. 备份当前活动槽位的 `boot`（以及可得的原厂 `boot.img`）。
2. 用 SukiSU-Nova 管理器 / Kernel Flasher 的 AnyKernel3 刷入流程，或支持 sideload 的 Recovery：
   `adb sideload AK3_NX729J_SukiSU_Nova_35207-7_SUSFS_5.15.167.zip`
3. 只写当前槽位 `boot`，**不要**写 `init_boot`、`vendor_boot`、`dtbo`。
4. 重启后到 SukiSU-Nova 管理器确认版本 `35207-7`、SUSFS `v2.4.0`（inline hooks）启用；SUSFS 隐藏项需在管理器的 SUSFS 页面配置启用。
5. 验证 sysfs 隐藏：`ls -ld /sys/module/kernelsu` 应显示 `No such file or directory`。
6. 救砖：`fastboot flash boot_a <你备份的原厂 boot.img>`（槽位以实际为准）后 `fastboot reboot`。备用 `boot_*.img` 由 AOSP testkey 签 AVB footer，未禁用 AVB 校验时不能直接 fastboot 刷，优先用 AnyKernel3 zip。

## 仓库结构

```text
.github/workflows/build.yml                 # 实际执行的 CI 工作流
harness/scripts/build.sh                    # 构建编排（同步 AOSP、集成 SukiSU-Nova builtin、SUSFS、编译）
harness/scripts/verify.sh                   # 静态校验 + 编译后校验（fragment、字符串、ABI/KMI 门禁）
harness/scripts/package.sh                  # 打包 AK3 zip / Image.gz / boot.img / SHA256SUMS
harness/config/sukisu_nova.fragment         # 内核配置片段（KSU + KPM + 全部 SUSFS 子选项）
harness/anykernel3/anykernel.sh             # AnyKernel3 刷入脚本（只写 boot，保留槽位/KMI 检查与备份）
harness/patches/nova_selinux_hide_susfs_compat.py   # Nova builtin <-> SUSFS SELinux-hide 兼容修复
harness/patches/nova_hide_sysfs_module.py   # 隐藏 /sys/module/kernelsu
harness/patches/harden_susfs_fsnotify.py    # SUSFS fsnotify 生命周期修复（上游）
harness/susfs/                              # 固化的 SUSFS v2.4.0 核心文件与 gki-android13-5.15 补丁
```

## 说明与限制

- 仅编译与静态校验，**未在真机验证**；首次刷入请做好备份与救砖准备。
- 本构建仅针对 RedMagicOS 10.0.12（Android 15，内核 `5.15.167-android13-8`）；其他版本/机型请勿混刷。
- KPM 仅编译内核侧桥接；完整使用需在管理器的 KPM 修补入口对当前槽位 boot 注入 KernelPatch 载荷后重启（属于管理器操作），重新刷 AK3 会覆盖该修补，需要重新做。
- 内核侧 SukiSU 版本码固定为 35207 以匹配对应管理器；管理器升级 versionCode 后需重新编译并更新版本码。
- SUSFS 隐藏效果取决于管理器配置、检测器版本与使用场景，不保证绕过所有检测；本仓库不鼓励用于游戏作弊或规避风控。
- 本仓库只包含构建脚本、补丁与配置，不包含内核源码本体、AnyKernel3 二进制工具本体或管理器 APK，也不包含任何刷机自动化脚本。内核与补丁来自各自上游，遵循 GPL-2.0/GPL-3.0 等上游许可证；构建产物由 GitHub Actions 生成，不随仓库提交。
