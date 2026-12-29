---
id: bundleddependencies
title: 内嵌依赖的处理
description: 这个文档讲述了 openRuyi 的内嵌依赖策略。
slug: /guide/packaging-guidelines/BundledDependencies
---

# 内嵌依赖的处理

本文规定 openRuyi 软件包中内嵌依赖的处理方式，旨在统一管理第三方依赖，降低软件包的维护成本和安全风险。

内嵌依赖 (Bundled or Vendored Dependencies) 是指随上游项目提供，并由该项目直接使用的第三方代码或资源副本，而不是由 openRuyi 中独立维护的软件包提供的依赖。常见形式包括:

 - **内嵌第三方源码**: 上游项目在源码树中直接包含其他项目的源码副本，例如 `third_party`、`deps` 或 `bundled` 目录。
 - **上游提供的 vendor 依赖**: 上游项目通过语言包管理工具预先收集的依赖源码，例如 `vendor` 目录或独立发布的 `*-vendor.tar.*` 归档。

由 openRuyi 独立维护的软件包提供的依赖源码，即使在构建时组织为本地 `vendor` 目录，也不属于内嵌依赖。

将内嵌依赖移除或禁用，并改为使用独立维护的软件包的过程，称为依赖剥离 (Unbundling)。

## 为什么禁止内嵌依赖

在打包 openRuyi 的软件包时，应当尽可能避免将多个上游项目的副本捆绑到同一个 openRuyi 软件包中，这是因为:

 - **简化安全更新**: 对于动态链接的共享库，在应用二进制接口 (ABI) 保持兼容的情况下，更新共享库通常无需重新构建使用该库的软件包。对于静态链接的依赖，维护者可以集中修复相应的依赖软件包，并根据构建依赖关系识别和重新构建受影响的软件包。
 - **减少资源占用和符号冲突**: 重复安装相同的库或资源会增加磁盘占用。在同一进程中混用系统共享库与私有库副本还可能引发符号冲突。
 - **降低供应链安全与许可证合规风险**: 独立维护依赖有助于追踪源码来源、版本和许可证。内嵌依赖可能包含许可证声明不完整的源码、难以审计的派生产物或预编译代码。

## 通用要求

### 依赖剥离

软件包应当剥离内嵌依赖，并使用 openRuyi 中独立维护的软件包。

 - 如果仓库中已有兼容的依赖软件包，必须使用该软件包，不得使用上游附带的副本。
 - 如果仓库中缺少所需的依赖，应当先将该依赖作为独立软件包引入。
 - 打包者应当在 `%prep` 阶段移除内嵌依赖的副本，或通过构建配置禁用这些副本。
 - 打包者必须确保 RPM Spec 中的构建依赖和运行时依赖声明完整。依赖声明可以使用 RPM 的自动生成机制。对于使用 `pkg-config` 查找的库，参见[使用 `pkgconfig(xxx)`](/docs/guide/packaging-guidelines/PkgConfigBuildRequires)。
 - 打包者必须验证构建过程实际使用声明的依赖，而非上游附带的副本。

### 离线构建与源码构建

为了实现[可复现构建](https://reproducible-builds.org/)的目标，软件包必须能够在无网络连接的环境中完成构建。软件包的构建脚本不得联网下载源码、依赖或其他构建输入。

构建过程不得直接使用上游提供的预编译代码替代源码构建，包括 ELF 可执行文件、预编译共享库和静态库。

对于由源码生成的混淆或压缩产物，打包者应当使用对应的源码重新生成。不得使用缺少对应人类可读源码的派生产物替代源码。

### 共享的非代码资源

可由多个应用使用的第三方非代码资源同样遵循依赖剥离原则。

例如，可独立使用的第三方字体必须单独打包，并安装到系统规定的字体目录中。应用应当依赖对应的字体软件包，不得重复安装该字体的私有副本。

关于字体的构建、命名及安装位置，参见[字体打包指南](/docs/guide/packaging-guidelines/FontPackagingGuidelines)。

## 特定语言的处理

C 和 C++ 等语言适用上述通用要求。对于支持动态链接的库，应当优先链接 openRuyi 提供的系统共享库。未在下文列出的语言包管理生态，代表 openRuyi 暂时没有收录计划。

### Perl

第三方 Perl 模块应当按 CPAN 发行版拆分为独立的 `perl-*` 软件包。软件包应当使用 `perl(...)` 能力声明模块依赖。

更多内容，参见 [Perl 打包指南](/docs/guide/packaging-guidelines/languages/Perl)。

### Go

 - 必须在构建准备阶段移除上游源码树中附带的 `vendor` 依赖。不得使用上游发布的 vendor 归档。
 - 必须将第三方 Go 库作为独立的 `go-*` 软件包管理，并将库源码安装至 `/usr/share/gocode/src`。
 - 必须使用 `go(...)` 能力声明 Go 库依赖。构建时应当使用 openRuyi 提供的 Go 打包宏，以引用系统中的依赖源码。

更多内容，参见 [Golang 打包指南](/docs/guide/packaging-guidelines/languages/Golang)。

### Rust

 - 不得使用上游源码中附带的第三方 crate 副本，例如 `vendor` 目录、`.cargo/vendor` 目录或上游发布的 vendor 归档。
 - 必须将第三方 crate 作为独立的 `rust-*` crate provider 包管理，并将 crate 源码安装至 `/usr/share/cargo/registry`。
 - 应当使用 `crate(...)` 能力声明 crate 依赖。构建时应当配置 Cargo 使用系统级 registry，并在离线模式下完成构建。

更多内容，参见 [Rust 打包指南](/docs/guide/packaging-guidelines/languages/Rust)。

### Python

第三方 Python 库应当拆分为独立的 `python-*` 软件包。软件包应当剥离上游源码中内嵌的第三方模块，并使用系统提供的模块完成构建和运行。

不得直接安装上游发布的 Wheel (`.whl`) 来生成 RPM 软件包。Python 软件包必须从源码构建，包括具有 C、C++ 或 Rust 原生扩展的 Python 软件包。可以在构建过程中从源码生成并安装 Wheel。

更多内容，参见 [Python 打包指南](/docs/guide/packaging-guidelines/languages/Python)。

### PHP

第三方 PHP 模块应当拆分为独立的 `php-*` 软件包，并使用 RPM 依赖关系引用这些模块。
