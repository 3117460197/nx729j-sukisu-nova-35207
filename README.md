# NX729J + SukiSU-Nova 35207-7 内核构建工程

为 **红魔 8 Pro+（NX729J，SM8550 / kalama）** 构建内置 **SukiSU-Nova（versionCode 35207，UAPI 7）**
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
| SukiSU-Nova | `SukiSU-Nova/SukiSU-Nova` | `4d2be92086794b33afad813e7e032dab99a97623` |
| SukiSU 版本码 | 内核 `Kbuild` | 固定 **35207**（`KSU_VERSION_FULL = v3.0.0-SukiSU-Nova-4d2be920`） |

## 相对上游 NX729J 工程的改动

1. `scripts/build.sh`：将 KernelSU-Next + SUSFS 集成段替换为 SukiSU-Nova 内置集成
   （`drivers/kernelsu -> SukiSU-Nova/kernel`，自动加入 `drivers/Makefile` 和 `drivers/Kconfig`）。
   构建时把 `kernel/Kbuild` 的 `KSU_VERSION` 固定为 `35207`，并把版本元数据查询用的 `CURL_BIN` 设为 `false`（离线确定性）。
2. `config/sukisu_nova.fragment`：新增片段，开启 `CONFIG_KSU=y` 与 `CONFIG_KPM=y`。
3. `scripts/verify.sh`：静态检查与后置校验改为 SukiSU-Nova 断言（`CONFIG_KSU=y`、`com.sukisu.nova` 与 `SukiSU-Nova` 字符串）。
4. `scripts/package.sh`：输出包命名为 `AK3_NX729J_SukiSU_Nova_35207-7_5.15.167.zip`，`build_info.txt` 改为 Nova 信息。
5. `anykernel3/anykernel.sh`：标题与结束提示改为 SukiSU-Nova；保留上游的 5.15/KMI 校验、槽位自动识别、刷前备份以及 `boot` 分区写入逻辑。
6. **未包含 SUSFS 补丁**：SukiSU-Nova 内核侧不提供上游 KernelSU-Next 的 `CONFIG_KSU_SUSFS_*` 集成，
   本次不强行套用 SUSFS 内核补丁，避免与 Nova 的 hook 冲突。

## 许可证

上游工程与 SukiSU-Nova 内核代码均为 GPL；本工程仅包含适配后的构建脚本与补丁说明。
