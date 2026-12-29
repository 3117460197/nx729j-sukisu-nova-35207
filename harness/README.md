# NX729J + SukiSU-Nova 35207-7 内核构建工程

为 **红魔 8 Pro+（NX729J，SM8550 / kalama）** 构建内置 **SukiSU-Nova（versionCode 35207，UAPI 7）** + **SUSFS v2.4.0**
的 GKI `android13-5.15` 内核 AnyKernel3 刷入包。

## 目标设备基线

| 项目 | 值 |
| --- | --- |
| 机型 | Nubia NX729J（红魔 8 Pro+） |
| 系统 | RedMagicOS 10.0.12（Android 15，2026-01-13 构建） |
| 内核 | 5.15.167-android13-8（`android13-5.15-2024-11_r4`，KMI generation 8） |
| 分区布局 | `boot_a/b` = 纯 GKI v4（`os_version=0`，96 MiB）；`init_boot` / `vendor_boot` / `dtbo` 保持不动 |
| 管理器 | SukiSU-Nova v3.0.1，versionCode **35207**，UAPI **7** |

## 组件版本

| 组件 | 来源 | 固定版本 |
| --- | --- | --- |
| NX729J 内核构建工程 | `Only7rb-coder/android_kernel_nubia_NX729J_KernelSU-Next_SUSFS` | `ad09be34a5ca720b66a291a7fe534d2c937284bc` |
| GKI 内核源码 | `android.googlesource.com/kernel/common` | 由上游脚本同步 `android13-5.15-2024-11_r4` |
| SukiSU-Nova | 官方 Gitea `shirkneko/SukiSU` 的 `builtin` 分支 | `c776d8abddc2e67a4cfed5f2b6acff0f6869ada1` |
| SUSFS | `simonpunk/susfs4ksu` `gki-android13-5.15` | `938c1b80d8e361e5d0a42fcb2c34bb1769c24aad`（v2.4.0）+ pershoot 两个共存修复 |
| SukiSU 版本码 | 内核 `kbuild-config/version.mk` | 固定 **35207**（`KSU_VERSION_FULL = v3.0.0-SukiSU-Nova-c776d8ab`） |

## 相对上游 NX729J 工程的改动

1. `scripts/build.sh`：将 KernelSU-Next + SUSFS 集成段替换为 SukiSU-Nova 内置集成
   （`drivers/kernelsu -> SukiSU-Nova/kernel`，自动加入 `drivers/Makefile` 和 `drivers/Kconfig`）。
   构建时把 `kernel/kbuild-config/version.mk` 的 `KSU_VERSION` 固定为 `35207`，并把版本元数据查询用的 `CURL_BIN` 设为 `false`（离线确定性）。
2. `config/sukisu_nova.fragment`：新增片段，开启 `CONFIG_KSU=y`、`CONFIG_KPM=y` 与全部 `CONFIG_KSU_SUSFS*` 子选项。
3. `scripts/verify.sh`：静态检查与后置校验改为 SukiSU-Nova 断言（`CONFIG_KSU=y`、`com.sukisu.nova` 与 `SukiSU-Nova` 字符串）。
4. `scripts/package.sh`：输出包命名为 `AK3_NX729J_SukiSU_Nova_35207-7_SUSFS_5.15.167.zip`，`build_info.txt` 改为 Nova 信息。
5. `anykernel3/anykernel.sh`：标题与结束提示改为 SukiSU-Nova；保留上游的 5.15/KMI 校验、槽位自动识别、刷前备份以及 `boot` 分区写入逻辑。
6. **SUSFS v2.4.0 接入**：使用官方 Gitea `builtin` 分支（UAPI 7，自带 SUSFS 桥接与 KPM），在 AOSP `android13-5.15-2024-11_r4` 源码上应用 `50_add_susfs_in_gki-android13-5.15.patch` 并放入 `fs/susfs.c`、`include/linux/susfs{,_def}.h`（已含 pershoot 的“无功能构建”与“SUSFS/Toolkit 共存”两处修复）；配置片段开启 `CONFIG_KSU_SUSFS=y` 及全部子选项，ABI/KMI 门禁仍要求与 AOSP `android_gki_aarch64.xml` 零漂移。
7. **Nova <-> SUSFS SELinux-hide 兼容**：官方 builtin 的 `ksu_selinux_hide_enabled` 为文件内 `static`，而 SUSFS 补丁在 `security/selinux/selinuxfs.c` 以 `extern` 引用它（会导致 vmlinux 链接失败）。`patches/nova_selinux_hide_susfs_compat.py` 把 `selinux_hide.c` 中的定义改为全局、`selinux_hide_arm64.c` 中的副本改为 `extern`；同时把 `security/selinux/{hooks,selinuxfs}.c` 中的 SUSFS UID 门从 `>= 10000` 收窄为 `>= 10000 && < 90000`（避免拦截 Android isolated/WebView sandbox 进程），并让 `selinux_hide.h` 的 `ksu_add_shit_to_list()` 忽略 `KSU_SEPOLICY_CMD_TYPE_STATE` 与 `KSU_SEPOLICY_CMD_TYPE_ATTR`（避免把现有系统域加入隐藏类型表）。
8. **SUSFS 片段**：`config/sukisu_nova.fragment` 除 `CONFIG_KSU=y`、`CONFIG_KPM=y` 外，开启 `CONFIG_KSU_SUSFS_INLINE_HOOK`、`SUS_PATH`、`SUS_MOUNT`、`SUS_KSTAT`、`SPOOF_UNAME`、`ENABLE_LOG`、`HIDE_KSU_SUSFS_SYMBOLS`、`SPOOF_CMDLINE_OR_BOOTCONFIG`、`OPEN_REDIRECT`、`SUS_MAP`、`PRIORITY_UID_FILTER`。

9. **隐藏内置 kernelsu 的 sysfs 节点（针对 Maple `path_quorum_existence`）**：官方 builtin 的 `block_modules` 参数权限为 `0440`，内核启动时由 `param_sysfs_builtin()` 为内置模块创建 `/sys/module/kernelsu/parameters/block_modules`，Maple 的多路路径仲裁（statx/open/目录项）会将其识别为 `path_quorum_confirmed:/sys/module/kernelsu`。`patches/nova_hide_sysfs_module.py` 做了两处修改：
   - `kernel/feature/module_blacklist.c`：`module_param_cb(block_modules, ..., 0440)` → 权限 `0`（内核 `parse_args()` 不检查 `perm`，cmdline 的 `block_modules=` 仍可解析；`ksud` 只是据此不再列出“由 SukiSU 配置的屏蔽模块”这一调试明细）；
   - `kernel/core/boot.c`：在 `kernelsu_init()` 末尾调用 `ksu_hide_sysfs_module_node()`，用 `kset_find_obj(module_kset, "kernelsu")` 找到旧的 kobject 后 `kobject_del()` + `kobject_put()` 移除（防御性，与 LKM 入口的 `kobject_del(&THIS_MODULE->mkobj.kobj)` 思路一致，但 built-in 没有 `THIS_MODULE`，所以按名字从 `module_kset` 查找）。

## 许可证

上游工程与 SukiSU-Nova 内核代码均为 GPL；本工程仅包含适配后的构建脚本与补丁说明。
