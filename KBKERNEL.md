# KBkernel for Xiaomi Mi 10 Ultra (`cas`)

本仓库（`K-Blaaaack/kbkernel_android_kernel_xiaomi_cas`）是 **KBkernel 家族的 Android/ARM64 成员**，以 GitHub fork 形式维护：

- 上游：`LineageOS/android_kernel_xiaomi_sm8250`（分支 `lineage-24.0`）
- 基线：Linux **4.19.325-cip136**，含 Xiaomi `cas` 设备树与 `vendor/xiaomi/cas.config`
- 目标：在保持 4.19 厂商 ABI 的前提下，把 BPF 子系统推进到 **5.15 级**，满足
  Android 18（26Q4 起 `netbpfload` 要求内核 ≥ 5.15）的加载链

## 许可证

GPL-2.0。`COPYING` 与所有源文件的版权头原样保留；本仓库的新增改动同样以
GPL-2.0 发布。上游与各作者的历史提交完整保留，不做 squash、不改写历史。

## 分支

| 分支 | 用途 |
|---|---|
| `lineage-24.0` | 与上游同名同步，**只读**，不 force-push |
| `kbkernel-cas-4.19` | KBkernel 工作分支：BPF 5.15 backport + 设备配置 + 版本上报 |

## BPF 5.15 合并

工作分支按 Linux 内核提交规范逐个 `git am -3` 落地
`xxtvrxx233/android_kernel_oplus_sm8250`（`mysterious-c17`，`0ef356d7..b0a64683`）
的 31 个提交，覆盖：

- atomic fetch / verifier 语义、arm64 BPF JIT 原子指令与 JMP32；
- callback 子程序、`bpf_for_each_map_elem`、异步 `bpf_timer`；
- `BPF_PROG_TYPE_SYSCALL`、perf-event link、BTF 生命周期与 `resolve_btfids`；
- cgroup sock_addr 返回标志、`NET_ACT_POLICE`；
- `newuname` 对 `netbpfload`/`netd`/`uprobestats` 上报 `5.15.136`（满足 A18 门槛）；
- boot 期 BPF 失败兜底。

每个 backport 提交保留原作者 `Signed-off-by` 与 `BACKPORT:` 标注；KBkernel 侧改动
追加 `Signed-off-by: YG <k-black@k-black.top>`（DCO）。

## 构建

```bash
export ARCH=arm64 SUBARCH=arm64
export CC=clang LD=ld.lld AR=llvm-ar NM=llvm-nm \
       OBJCOPY=llvm-objcopy OBJDUMP=llvm-objdump STRIP=llvm-strip
make O=out vendor/kona_defconfig
scripts/kconfig/merge_config.sh -O out out/.config \
       arch/arm64/configs/vendor/xiaomi/cas.config \
       arch/arm64/configs/vendor/xiaomi/kbkernel-bpf.config
make O=out olddefconfig
make O=out -j40 Image dtbs
```

产物：`out/arch/arm64/boot/Image`、`cas-sm8250-overlay.dtb`，再由 `mkbootimg`
打成 A/B 两槽可刷的 `boot.img`。

## 维护

- 变体：`cas`（KBkernel 家族，`pipeline/variants.tsv`）
- 版本串：`4.19.325-kbkernel-cas`
- 维护者：YG
