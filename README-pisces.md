# 小米 3 TD 内核合并记录（Android 9 阶段）

> 本文保留早期移植时的功能状态和测试记录。当前 Android 11 的编译方式、SELinux 策略版本和调频说明见 [README.md](README.md)。

## 分支

| 分支 | 说明 |
|---|---|
| `lineage-16.0-113` | 当时的开发分支，3.4.35 厂家树 + 上游 3.4.113 stable 合并 + Android 9 backport |
| `pisces-kk-oss` | 小米开源原始 3.4.35（基线） |

## 合并策略（3.4.35 → 3.4.113）

- **采用上游 3.4.113**：`fs/`、`mm/`、`drivers/usb/core|class`、`security/`、部分 `kernel/`、`sound/`
- **保留厂家实现**（Tegra 强耦合或 API 不兼容）：`net/`、`crypto/`、`sched/`、`time/`、
  `thermal/`、`regmap`、`workqueue`、`8250`、`usb/host`、`usb/storage`、`mmc core`、
  `i2c-tegra`、`ping/ip`
- 冲突处理：3-way merge（base=上游 3.4.35，ours=厂家树，theirs=3.4.113）

## Android 9 backport

| 项目 | 状态 | 说明 |
|---|---|---|
| `getrandom(2)` | ✅ | ARM `__NR 384`，阻塞实现 |
| `memfd_create(2)` | ✅ | ARM `__NR 385`，tmpfs 后端（无 sealing） |
| seccomp `SECCOMP_MODE_FILTER` | ✅ | 自带 classic BPF 解释器，用 `task_pt_regs()` 取寄存器，未改汇编入口 |
| SELinux policy 30 | ❌ | 早期内核最高支持版本 26。当前 lineage-18.1 已支持版本 29。 |
| `mmap_rnd_bits` | ⚠️ | 无该 sysctl，init 需跳过（TWRP 树已验证跳过方案） |

## 编译（独立）

```bash
export CROSS_COMPILE=arm-linux-androideabi-
make ARCH=arm tegra11_pisces_user_defconfig
make ARCH=arm zImage -j16
```

或由 Lineage 构建系统直接编译（`TARGET_KERNEL_SOURCE=kernel/xiaomi/pisces`，
defconfig `tegra11_pisces_user_defconfig`，工具链 `arm-linux-androideabi-4.9`）。

## 已验证

- TWRP 3.7.0_9 真机启动，root adb、MTP、Format Data 正常
- seccomp：ALLOW 过滤器放行、KILL 过滤器触发 SIGSYS
- 连续多次启动无 Oops/panic

## 已知问题

- `CONFIG_VT` + `console=tty0` 会触发 `con_insert_unipair` Oops（调试内核不要开 VT）
- 无 64-bit binder（32 位用户空间）
- hw_random 不可用（可忽略）
