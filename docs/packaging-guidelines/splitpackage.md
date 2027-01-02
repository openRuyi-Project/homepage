---
id: splitpackage
title: Package Splitting
description: This document outlines the package-splitting policy for openRuyi packages.
slug: /guide/packaging-guidelines/SplitPackage
---

# Package Splitting

This document outlines the package-splitting policy for openRuyi packages.

In general, package splitting applies when a single source package builds two or more RPM Spec–based binary packages. Packagers usually split packages for various reasons, such as separating different types of functionality or documentation.

Packagers must follow the following rules when writing an RPM Spec.

## Split by Major Functional Category

If a package provides multiple types of functionality, packagers MUST split it into major functional categories. They MUST NOT split a package solely along module or plugin boundaries. Splitting by major functional category reduces fragmentation and maintenance costs. It also helps users infer a package's purpose from its name.

When splitting a package by functionality, packagers MUST name subpackages in the form `%{name}-<feature>`, such as `%{name}-client` and `%{name}-server`. The following exceptions apply only to subpackage names.

1. Packagers MUST follow any specific naming rules that apply to the subpackage. If no specific rule applies, packagers MUST follow any established openRuyi naming convention for packages of the same type. Examples include Python modules (`python-*`), Go libraries (`go-*`), font packages (`fonts-*`), and SRPM macro packages (`*-srpm-macros`).
2. If a package provides multiple independently named subprojects (such as `clang`, `lld`, and `libomp` in the LLVM project, or `device-mapper` in `lvm2`), packagers MAY use their upstream names directly. The same applies to command-line tools with widely recognized names of their own (such as `xxd` in `vim` and `npm` in `nodejs`). A subpackage that provides the default version of a component MAY use the component name (for example, `llvm` from `llvm-defaults`).
3. If a shared library has an upstream or commonly used name distinct from that of the main package, packagers MAY name the subpackage after the library (such as `libnm` from `NetworkManager`).
4. Subpackages that extend a specific host framework MAY use the framework name as a prefix (such as `dracut-*` modules and `kernel-install-*` plugins). Distribution-specific configuration packages MAY use the distribution name as a prefix (such as `openruyi-authselect-profiles`).


## Naming

When splitting by functionality, subpackage names should clearly indicate their purpose, and packagers should avoid names based on implementation details. For example, packagers should avoid names such as `%{name}-featureX-moduleY`, which reflect internal code structure rather than user-facing functionality.

Once packagers introduce a subpackage name, they should keep it stable for as long as possible. Packagers should avoid renaming whenever possible. If renaming or split-package migration is unavoidable, packagers must use mechanisms such as `Obsoletes` and `Provides` to ensure a smooth upgrade path.

### Separators

Packagers MUST use hyphens (`-`) to separate the components of a package name. They MUST NOT use underscores (`_`), plus signs (`+`), periods (`.`), or other characters as separators. Exceptions apply when these characters are part of the upstream name of the software, library, or plugin, or when explicitly permitted by the [Naming Guidelines](/docs/guide/packaging-guidelines/Naming).

## Development Files

Unless a more specific file placement rule applies, packagers MUST place development files in the corresponding `-devel` subpackage. The development package for the main package MUST be named `%{name}-devel`. A separate development package for an independently named subpackage MAY use the form `<subpackage>-devel` (for example, `libnm-devel`).

For static libraries, follow the `-static` package requirement in the [Package Review Guidelines](/docs/guide/review/ReviewGuidelines).

### Which Library Files Belong in the Development Package

For system shared libraries installed in `%{_libdir}` and accessible through the dynamic linker's search path, packagers SHOULD distinguish three types of files.

1. **The real library file** belongs to the runtime package. Packagers SHOULD place it in the main package and MUST NOT place it in `-devel`. This rule also applies to real library files with unversioned names.

   Example: `%{_libdir}/libfoo.so.3.2.0`

2. **The SONAME symlink** belongs to the runtime package. Packagers SHOULD place it in the main package and MUST NOT place it in `-devel`.

   Example: `%{_libdir}/libfoo.so.3 -> libfoo.so.3.2.0`

   The dynamic linker looks up the library by its SONAME. If the real library file has a different name, packagers SHOULD ensure that the corresponding symlink exists. The upstream installation process usually creates this symlink.

3. **The unversioned symlink** is a development file if it is used only for compilation or linking. In that case, packagers MUST place it in the corresponding `-devel` subpackage.

   Example: `%{_libdir}/libfoo.so -> libfoo.so.3.2.0`

   If a program needs the unversioned symlink to load the library at runtime, packagers MUST place the symlink in the corresponding runtime package. This rule also applies when the symlink is used for both development and runtime loading.

### What the Development Package Should Contain

Development files generally include the following items.

* Headers used to compile other software (such as `*.h` files under `/usr/include`)
* `pkgconfig/*.pc` files and CMake package configuration files that provide include paths, compiler options, or linker information to other software
* Unversioned symlinks or linker scripts used only for compilation or linking (such as `libfoo.so`, as described above)

If a pkg-config or CMake configuration file serves only to locate a tool, a module directory, or a data directory, packagers MAY ship it with the corresponding package.

### Handling Plugins and Private `.so` Files

Some programs load plugins or modules by file name at runtime (for example, `libcephsqlite.so`). These files are usually installed in private directories. Packagers SHOULD ship these `.so` files in the main package or the relevant functional subpackage. Even when these files are installed in `%{_libdir}`, packagers MUST NOT place them in `-devel` solely because their names are unversioned.

If RPM automatically generates global `Provides` or `Requires` entries that refer to private libraries, packagers MUST filter out those entries. They MUST retain the dependencies of private libraries on public libraries.

## Documentation

If a package includes documentation and the total size of the documentation is large, packagers must place the relevant files in a dedicated subpackage named `%{name}-doc`.

The packager’s judgment defines “large”, and size alone does not limit this definition. It may refer to either the total size of the files or the number of files.

## Recommended Rules

### Runtime Libraries

If a package ships runtime libraries, packagers should not place the related files in a separate subpackage such as `%{name}-libs`. For now, such files may remain in the main package, with an explicit dependency declaration such as:

```specfile
Provides:       %{name}-libs = %{version}-%{release}
```

At the same time, the `%files` section should document, in comments, which files are runtime libraries, to facilitate review and any future migration. For example:

```specfile
%files
# ...
# samba libs
%{_libdir}/libdcerpc-samr.so.*
# ...
# client libs
%{_libdir}/libdcerpc-binding.so.*
# ...
```

Note: for packages shipping shared libraries, it is generally unnecessary to call `ldconfig` explicitly in scriptlets.

#### Exceptions for Splitting Out Runtime Library Packages

The policy recommends a separate runtime library package when any of the following conditions apply:

* Multiple unrelated software packages require the library, i.e., it has become a “platform” or “general-purpose” library.

* Packagers need to deliver security updates or ABI changes for the library independently of the main program, for example, to satisfy operational requirements.

* Use cases require parallel installation of multiple ABIs.

### Subpackage Dependencies

If a subpackage depends on the main package, it must require an exact version match of the main package. This exact version match avoids mismatches between headers or linker files and the runtime libraries:

```specfile
Requires:       %{name}%{?_isa} = %{version}-%{release}
```

In addition, the policy recommends appending `%{?_isa}` to the main package name to make the dependency architecture-specific, thereby avoiding incorrect dependency resolution in multilib environments.

### Language Packs

Packagers must split translation and locale resources into a separate subpackage. See [Language Packs](/docs/guide/packaging-guidelines/LangPacks) for details.
