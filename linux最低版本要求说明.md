# 结论

**能做到的最低现实版本是 glibc 2.35（Ubuntu 22.04 / Debian 12 / Fedora 36+），方案是给 Linux 构建换 `ubuntu:22.04` 容器。再往下（Debian 11 / glibc 2.31）需要维护第二套 WebKit 4.0 代码线，不建议。** 依据与方案如下。

---

## 一、为什么现在是 2.39，地板由什么决定

四个 Linux 产物的 glibc 下限都由**构建机的 glibc** 决定，而不是 Rust：

| 产物 | glibc 下限来源 |
|---|---|
| deb / rpm / tar.gz | `mbvue` 二进制链接时记录的 `GLIBC_x.y` 符号版本（构建机 = 24.04 → 2.39） |
| AppImage | 除 glibc 家族外所有库都随包捆绑（webkit/gtk/libstdc++ 来自构建机），这些 .so 自己带着 `GLIBC_2.39` 符号版本要求，老系统上 dlopen 直接失败 |

Rust 本身不是瓶颈：x86_64 linux-gnu 目标的官方基线是 glibc 2.17，我们这种纯逻辑代码用不到新符号。**瓶颈是构建机上那套 WebKitGTK。**

## 二、webkit2gtk-4.1 的发行版可用性才是硬地板

deb/rpm 不捆绑库，依赖目标系统的 `libwebkit2gtk-4.1-0`；AppImage 捆绑的 4.1 库也只能来自有它的发行版：

| 发行版 | glibc | webkit2gtk-4.1 包 | 可行性 |
|---|---|---|---|
| Ubuntu 22.04 | 2.35 | ✅ 有 | **最优地板** |
| Debian 12 | 2.36 | ✅ 有 | 同上档 |
| Ubuntu 20.04 / Debian 11 | 2.31 | ❌ 只有 4.0（libsoup2） | 需要第二套代码线 |
| CentOS 7 | 2.17 | ❌ | 不可行 |

## 三、方案对比

**方案 A（推荐）：Linux job 改在 `container: ubuntu:22.04` 里构建**
- 地板降到 **2.35**，覆盖 Ubuntu 22.04 LTS（存量巨大）/ Debian 12 / Fedora 36+
- 不用 GitHub 的 `ubuntu-22.04` runner 镜像（面临退役），用 `ubuntu-latest` 宿主 + 容器，**不怕 runner 镜像退役**
- 改动面：workflow 里加 `container:` + 容器内手动装 `git/curl/node/pnpm/rustup`（dtolnay/setup-node 等在容器内可用）+ `libwebkit2gtk-4.1-dev`；打包脚本零改动
- 风险低：我们已去掉了 linuxdeploy gtk 插件（上一轮的坑与本方案无交集）；deb 的显式 depends 在 22.04 上同样成立

**方案 B（仅在有真实需求时）：再降 Debian 11 / glibc 2.31**
- 需要给 Linux 壳加一条 **webkit2gtk-4.0（libsoup2）** 代码线（`webkit2gtk` crate 0.18，API 几乎同名，但 crate 版本/feature 是另一套）
- 代价：双 crate 线维护、libsoup2 已停止安全更新、双倍测试面。**不建议**，除非明确有 2021 年前发行版的用户

**方案 C（不可行）：musl 静态链接**
- GTK/WebKit 体系依赖动态 dlopen、NSS、glibc 特有行为，静态化不现实

