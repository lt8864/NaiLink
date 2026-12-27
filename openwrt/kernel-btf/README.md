# dae 安装所用的备用 BTF

此目录只收录与官方固件构建对应的精简 BTF。发布清单用固件名称、版本、源码修订、目标、包架构、包格式、内核版本和已安装的内核包版本共同匹配。安装时优先读取系统 BTF，其次使用本固件的软件源，最后才使用发布附件。候选文件通过 BTF 解析和 eBPF 探针后才会写入内核加载器的标准搜索路径。

| 官方 OpenWrt 25.12.6 目标 | 架构 | 官方 SDK SHA-256 |
| --- | --- | --- |
| [rockchip/armv8](https://downloads.openwrt.org/releases/25.12.6/targets/rockchip/armv8/) | aarch64_generic | `2a45cbfa7e6cce588d006039205afba03bd242e90d2df4dc442920716a642ce0` |
| [x86/64](https://downloads.openwrt.org/releases/25.12.6/targets/x86/64/) | x86_64 | `1864152619092e781fa36a401960c8e9ae42d6a364c44ee5f0b197ca5f3c0fcc` |

生成使用官方 SDK 中的 Linux 6.12.112 内核头文件、配置和交叉编译器，并用 pahole 1.30 将 [dae 上游的三个 BTF 源文件](https://github.com/daeuniverse/openwrt-packages/tree/e104a4930c5fc4f625f3355257626495685424f5/src) 编译为独立 BTF。将固定提交里的 `shadow_btf_core.c`、`shadow_btf_modules.c` 和 `shadow_btf_private.c` 放在同一目录后，在 Linux 上运行

```sh
bash openwrt/build-kernel-btf.sh SDK SDK_SHA256 6.12.112 KERNEL_ARCH CROSS_PREFIX STUB_DIRECTORY /path/to/pahole OUTPUT
```

rockchip 使用 `arm64` 和 `aarch64-openwrt-linux-musl-`。x86 使用 `x86` 和 `x86_64-openwrt-linux-musl-`。配套内核构建选项和源码来自表中对应的官方目标目录及 SDK；发布校验以 `index.json` 的文件摘要为准。

其他 OpenWrt 目标、iStoreOS 和 ImmortalWrt 继续使用各自固件的 BTF 或软件源。增加备用附件时需要对应目标的 SDK、内核 ABI 和真实内核验收。ARMv7、MIPS 大端及小端保持实验支持，同一架构的不同固件仍可能缺少 dae 所需的内核能力。

## 自定义固件通配条目（ZTE G7615/G7615V2、友华 PT1570-R10-4GE）

以下两条是通配条目：`firmware`/`release`/`revision`/`kernel_package_version`
为 `*`，只按 target + 架构 + 包格式 + 内核版本四元组匹配。自定义固件
（ZWRT、ImmortalWrt taurus）的 `DISTRIB_*` 与内核包版本无法钉死到单次
构建，精确八字段身份哈希必然匹配不上；通配路径不要求 `DISTRIB_TAINTS`
为空，但其余四道闸不变：发布清单记录 SHA-256 校验、BTF 解析探针、
带候选文件的 eBPF 内核探针、目标文件已存在绝不覆盖。探针不过就不安装。

| 目标 | 适用机型/固件 | 内核 | 附件 |
| --- | --- | --- | --- |
| `zte/zx279133` | ZTE G7615 / G7615V2，ZWRT（ImmortalWrt 系）原版 | 7.3.10 | `nailink-btf-zwrt-zte-zx279133-7.3.10.btf` |
| `taurus/generic` | 友华 PT1570-R10-4GE，ImmortalWrt（rtl9617c）原版 | 6.18.x（生成时回填实际版本） | `nailink-btf-immortalwrt-taurus-<内核版本>.btf` |

生成方法：`.github/workflows/kernel-btf.yml`（手动触发）分别 checkout
`lt8864/ZWRT@next` 与 `lt8864/rtl9617c-immortalwrt@master`，用最小 seed
（只选 target+device，不带 honk/PassWall2 等包选择，内核配置保持原版）
defconfig 后编 toolchain 并 `target/linux/compile`，拼 SDK 等价目录
（`build_dir` 内唯一 `autoconf.h` 的内核树 + `staging_dir` 交叉 gcc），
用 pahole 1.30 与 dae 上游固定提交的三个 `shadow_btf_*.c` 跑
`openwrt/build-kernel-btf.sh`。勾选 `commit_back` 时把 `.btf` 提交回本
目录，并同步回填 `index.json` 对应条目的 `kernel`、`file` 与 `sha256`。

`index.json` 里通配条目的 `sha256` 全零是占位：附件尚未生成，
`manifest.py` 会跳过占位条目、绝不打包；生成回填后才随发布包分发。

注意：BTF 只对生成所用内核源码+配置有效。固件内核版本或配置变更后
必须重新生成；通配匹配放宽的是固件身份字段，不是内核 ABI——最终是否
可用以安装时 eBPF 探针结果为准，仍需在三台实机上验收 dae 透明代理
（节点连通、DNS、IPv4/IPv6 分流）后才算支持成立。

生成脚本注意：`openwrt/build-kernel-btf.sh` 的 stub 编译 flags 带
`-fms-extensions`。内核 6.19 起 kbuild 启用该扩展，新头文件依赖它——
如 7.3 `net/sock.h` 的 `socket_lock_t` 把 tagged struct `slock_owned`
匿名包含在 union 里，缺此 flag 时 `slock`/`owned` 不是成员、stub 编译
直接报错（官方 6.12 SDK 头文件未用该扩展，所以上游原脚本没暴露）。

## 配套 kmod 附件（sched-core / sched-bpf / veth）

`daed-router` 依赖 `kmod-sched-core`、`kmod-sched-bpf`、`kmod-veth`。
三台原版固件的软件源没有 target packages 源、内核也未内置这三个模块
（2026-12-27 ZWRT zte/zx279133 7.3.10 实机确认：BTF 探针已过，安装卡
在依赖无包）。因此 `kernel-btf.yml` 在生成 BTF 后追加
`CONFIG_PACKAGE_kmod-{sched-core,sched-bpf,veth}=m` 再编一轮，打包
`bin/targets/*/*/packages/kmod-*.apk`；勾选 `commit_back` 时提交到
`kmods/<zte|pt1570>/` 并在 `kmods/kmods.json` 记录 target、kernel、
文件名与 sha256。`devices-package.yml` 把两组打进一键包
`assets/kmods/<zte|pt1570>/`（缺失只警告，兼容旧仓库状态）。

顺序上 BTF 先用原版 seed 生成、之后才改 seed 编 kmod；且 ZTE 内核
fragment 里 `NET_SCH_INGRESS`/`NET_CLS_BPF`/`VETH` 本来就是 `=m`，
选包不改内核配置，kmod 的 vermagic 与原版固件一致，`apk add` 可正常
满足 `kernel (=<版本>~<vermagic>)` 依赖。安装器在 preflight 前检查：
三包缺失且包内有与 `DISTRIB_TARGET` 匹配的一组（`zte/zx279133`→zte、
`taurus/generic`→pt1570）时先本地 `apk add --allow-untrusted` 并
modprobe；已装则跳过，无本地组则保持原软件源报错。vermagic 不一致时
明确报错停止，**不用** `--force-broken-world`——apk 文档明确它会删除
world 约束、且仍装不了依赖不满足的包。固件内核版本/配置变更后，BTF
与 kmod 必须同批重新生成。
