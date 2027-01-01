# 小米 3 TD（pisces）内核

**Linux 3.4.113-xiecore-v2.0**，供 NVIDIA Tegra 4（T114）版小米 3 运行 LineageOS 18.1 / Android 11。源码以小米 3.4.35 厂商树为基础，合入部分 3.4.113 stable 更新并保留 Tegra 平台驱动。详见[早期合并记录](README-pisces.md)和 [Linux 上游说明](README)。

## 构建与配套

将 `lineage-18.1` 分支放在 `kernel/xiaomi/pisces`，按[设备树构建指南](https://github.com/xiexgxgxgxg/android_device_xiaomi_pisces/tree/lineage-18.1#源码构建)准备其他仓库及平台补丁。内核使用 ARM 32 位、[tegra11_pisces_user_defconfig](arch/arm/configs/tegra11_pisces_user_defconfig) 和 `arm-linux-androideabi-4.9`。工具链、编译参数和镜像布局由 [BoardConfig.mk](https://github.com/xiexgxgxgxg/android_device_xiaomi_pisces/blob/lineage-18.1/BoardConfig.mk) 指定。

在 Android 源码根目录用 Bash 执行以下命令。

```bash
export OUT_DIR=out-pisces LC_ALL=C LANG=C
source build/envsetup.sh
lunch lineage_pisces-user
m bootimage
```

输出为 `out-pisces/target/product/pisces/boot.img`。单独的 `zImage` 缺少 ramdisk，不能直接当作启动镜像刷入。发布完整系统请运行 `m bacon`，配套更新 `boot` 与 `system`。

**SELinux**　当前内核支持策略版本至 29，系统以 Enforcing 运行。仅支持版本 26 的旧内核无法加载当前策略。Android 11 的 [sepolicy 兼容补丁](https://github.com/xiexgxgxgxg/android_device_xiaomi_pisces/blob/lineage-18.1/patches-18.1/system-sepolicy.patch) 会移除旧内核不支持的 ioctl 扩展权限规则及对应断言，保留普通权限和 neverallow 检查。

## CPU 调频与供电保护

[设备启动脚本](https://github.com/xiexgxgxgxg/android_device_xiaomi_pisces/blob/lineage-18.1/ramdisk/init.pisces.rc) 在启动早期将 CPU 上限设为 510 MHz。系统启动完成后使用 `interactive`，配置上限为 1530 MHz。实际运行频率还受负载、温控、供电预算和下面两项保护约束。

| 触发条件 | 动作 | 实现 |
| --- | --- | --- |
| 2 个在线 CPU 同时请求至少 1020 MHz | 共享频率上限为 1224 MHz | [cpu-tegra.c](arch/arm/mach-tegra/cpu-tegra.c) |
| 至少 3 个在线 CPU 同时请求至少 1020 MHz | 共享频率上限为 1020 MHz | [cpu-tegra.c](arch/arm/mach-tegra/cpu-tegra.c) |
| Palmas 触发 VSYS 低压中断 | 将 CPU 最高频率临时限制到 816 MHz，持续 30 秒。再次触发会续期。 | [中断处理](drivers/mfd/palmas.c) · [板级回调](arch/arm/mach-tegra/board-pisces-power.c) |

计数依据是在线 CPU 的频率请求，不能用应用线程数推算。VSYS 监测阈值保留为 2950 mV。它测量系统供电轨，无法用 Android 显示的电池端电压直接判断是否触发。

## 实机检查

```bash
adb shell uname -r
adb shell getenforce
adb shell cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_max_freq
adb shell cat /sys/devices/system/cpu/cpu0/cpufreq/stats/time_in_state
adb shell cat /proc/interrupts | grep palmas_vsysmon
```

启动完成后核对版本和 SELinux 状态。在负载前后分别读取驻留时间和中断计数，比较增量。部分节点可能需要调试权限。单次读取 `scaling_max_freq` 只能看到当时的上限。

一台 USB 供电的实机完成了三轮递增负载、一轮持续负载和 32 次负载切换，期间未重启，也未观察到 VSYS 中断。该结果无法排除低温、拔线或电池老化条件下的供电问题。排查异常重启时请记录供电方式、温度、负载和重启前后的日志。
