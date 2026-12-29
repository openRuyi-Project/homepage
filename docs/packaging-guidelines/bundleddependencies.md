---
id: bundleddependencies
title: Handling Bundled Dependencies
description: This document describes openRuyi's policy for bundled dependencies
slug: /guide/packaging-guidelines/BundledDependencies
---

# Handling Bundled Dependencies

This document specifies how openRuyi packages handle bundled dependencies. The goal is to manage third-party dependencies centrally and reduce package maintenance costs and security risks.

Bundled dependencies (also known as vendored dependencies) are copies of third-party code or resources that an upstream project supplies and uses directly instead of dependencies from independently maintained openRuyi packages. Common forms include:

 - **Bundled third-party source code**: Copies of other projects' source code that an upstream project includes in its source tree, for example, in the `third_party`, `deps`, or `bundled` directories.
 - **Upstream-provided vendored dependencies**: Dependency source code that an upstream project collects in advance with a language package management tool, for example, in a `vendor` directory or a separately distributed `*-vendor.tar.*` archive.

Dependency source code from independently maintained openRuyi packages does not constitute a bundled dependency, even when the build process organizes it into a local `vendor` directory.

The process of removing or disabling bundled dependencies and using independently maintained packages instead is called unbundling.

## Why Bundled Dependencies Are Prohibited

Packagers SHOULD avoid bundling copies of multiple upstream projects into a single openRuyi package whenever possible, for the following reasons:

 - **Simpler security updates**: For dynamically linked shared libraries, updating a shared library usually does not require rebuilding packages that use it, provided its application binary interface (ABI) remains compatible. For statically linked dependencies, maintainers can fix the corresponding dependency packages centrally. They can then use build dependency relationships to identify and rebuild the affected packages.
 - **Reduced resource usage and symbol conflicts**: Installing multiple copies of the same library or resource increases disk usage. Mixing system shared libraries and private copies of libraries in the same process can also cause symbol conflicts.
 - **Reduced supply chain security and license compliance risks**: Maintaining dependencies independently helps track source origins, versions, and licenses. Bundled dependencies can contain source code with incomplete license declarations, derived artifacts that are difficult to audit, or precompiled code.

## General Requirements

### Unbundling Dependencies

Packagers SHOULD unbundle dependencies and use independently maintained openRuyi packages.

 - If the repository already contains a compatible dependency package, packagers MUST use that package. They MUST NOT use the copy that upstream supplies.
 - If the repository does not contain a required dependency, packagers SHOULD introduce it as a separate package first.
 - Packagers SHOULD remove copies of bundled dependencies in the `%prep` stage or disable them through the build configuration.
 - Packagers MUST ensure that the RPM spec file declares all build and runtime dependencies. Packagers MAY use RPM's automatic dependency generation mechanisms. For libraries that the build system discovers through `pkg-config`, see [Using `pkgconfig(xxx)`](/docs/guide/packaging-guidelines/PkgConfigBuildRequires).
 - Packagers MUST verify that the build process uses the declared dependencies, not the copies that upstream supplies.

### Offline and Source Builds

To work toward [reproducible builds](https://reproducible-builds.org/), packages MUST build successfully without network access. Package build scripts MUST NOT download source code, dependencies, or other build inputs over the network.

Build processes MUST NOT use upstream-provided precompiled code as a substitute for building from source. Examples include ELF executables, precompiled shared libraries, and precompiled static libraries.

Packagers SHOULD regenerate obfuscated or compressed artifacts from their corresponding source code. Packagers MUST NOT use derived artifacts in place of source code if the corresponding human-readable source code is unavailable.

### Shared Non-Code Resources

The same unbundling rules apply to third-party non-code resources that multiple applications can use.

For example, packagers MUST distribute reusable third-party fonts in separate packages and install them in the designated system font directories. Applications SHOULD depend on the corresponding font packages. Applications MUST NOT install duplicate private copies of these fonts.

For font builds, naming, and installation paths, see the [Font Packaging Guidelines](/docs/guide/packaging-guidelines/FontPackagingGuidelines).

## Language-Specific Requirements

The general requirements above apply to languages such as C and C++. For libraries that support dynamic linking, packagers SHOULD prefer to link against the system shared libraries that openRuyi provides. At present, openRuyi has no plans to include packages from language package management ecosystems not listed below.

### Perl

Packagers SHOULD package third-party Perl modules separately as `perl-*` packages based on their CPAN distributions. Packagers SHOULD declare module dependencies using `perl(...)` capabilities.

For more information, see the [Perl Packaging Guidelines](/docs/guide/packaging-guidelines/languages/Perl).

### Go

 - Packagers MUST remove vendored dependencies included in the upstream source tree during the build preparation stage. They MUST NOT use vendor archives published by upstream.
 - Packagers MUST maintain third-party Go libraries as separate `go-*` packages and install their source code under `/usr/share/gocode/src`.
 - Packagers MUST declare Go library dependencies using `go(...)` capabilities. During the build, packagers SHOULD use openRuyi's Go packaging macros to reference dependency source code on the system.

For more information, see the [Golang Packaging Guidelines](/docs/guide/packaging-guidelines/languages/Golang).

### Rust

 - Packagers MUST NOT use copies of third-party crates that upstream includes in its source tree, such as those in the `vendor` or `.cargo/vendor` directories. They MUST NOT use upstream-provided vendor archives.
 - Packagers MUST maintain third-party crates as separate `rust-*` crate provider packages and install their source code under `/usr/share/cargo/registry`.
 - Packagers SHOULD declare crate dependencies using `crate(...)` capabilities. Packagers SHOULD configure Cargo to use the system registry and complete the build in offline mode.

For more information, see the [Rust Packaging Guide](/docs/guide/packaging-guidelines/languages/Rust).

### Python

Packagers SHOULD split third-party Python libraries into separate `python-*` packages. Packagers SHOULD unbundle third-party modules from the upstream source tree and use system-provided modules at build time and runtime.

Packagers MUST NOT directly install upstream-provided wheel files (`.whl`) to produce RPM packages. Packagers MUST build Python packages from source, including packages with native C, C++, or Rust extensions. Packagers MAY generate and install wheels from source during the build.

For more information, see the [Python Packaging Guidelines](/docs/guide/packaging-guidelines/languages/Python).

### PHP

Packagers SHOULD split third-party PHP modules into separate `php-*` packages and declare the corresponding RPM dependencies.
