---
id: kdepackageupgrades
title: KDE 软件包升级规则
description: openRuyi KDE 各发布系列的同步升级要求及例外审阅流程。
slug: /guide/packaging-guidelines/KDEPackageUpgrades
toc_max_heading_level: 4
---

# KDE 软件包升级规则

本规则仅适用于 openRuyi KDE。labwc 暂无此项要求。

## 按发布系列同步升级

**openRuyi 收录的同一发布系列的软件包必须同步升级，保持上游版本号一致。** 未经 desktop 组审阅同意，禁止单独升级其中一个或部分包，也禁止在整组升级时将个别包留在旧版本。

版本一致性以 RPM spec 中的 [`Version` 字段](/docs/guide/packaging-guidelines/Versioning) 为准，包括补丁版本号。各包的下游打包修订号 `Release` 可以不同。

升级前，请在 [KDE 官方源码清单目录](https://invent.kde.org/websites/kde-org/-/tree/master/content/info/sources) 中找到目标版本的清单，按上游组件名与下方各系列的包名对照表核对。注意新增、移除、改名或转入其他系列的组件。

| 发布系列 | openRuyi 源码包数 | 上游清单文件名 |
| --- | ---: | --- |
| [KDE Frameworks 6](#kde-frameworks-6) | 65 | `source-kf-<版本>.html` |
| [KDE Plasma](#kde-plasma) | 41 | `source-plasma-<版本>.html` |
| [KDE Gear](#kde-gear) | 14 | `source-releases-<版本>.html` |

包名前缀只能作为参考。例如，`plasma-wayland-protocols` 独立发布，无需与 Plasma 保持同一版本。

[KDE Frameworks 的 Tier 分级](https://develop.kde.org/products/frameworks/#organization) 描述框架之间的编译期依赖。安排构建顺序时可以参考分级，但各层仍须同步升级。例如，升级 `kf6-kconfig`（Tier 1）时，`kf6-kcrash`（Tier 2）、`kf6-kio`（Tier 3）等同系列包也要一起升级。

## 升级顺序

**KDE Frameworks → KDE Plasma**。必须先完成 Frameworks 的升级，再开始升级 Plasma。

**KDE Gear 不受上述顺序限制**，可以在任意阶段升级。Gear 系列内部仍须同步升级。

## 例外审阅

如确需单独升级某个包，或在整组升级时暂缓升级某个包，请在 Pull Request 中说明涉及的包、当前版本、目标版本及原因。**相关变更必须经 desktop 组审阅并明确同意后才能合并。**

例如，只升级 `kwin`，或升级其余 Plasma 包时将 `kwin` 留在旧版本，两种情况都需要批准。

## 软件包分组清单

openRuyi 后续可能收录更多软件包，以下清单未必能及时更新，升级前请对照上游发布清单核实仓库中实际收录的软件包。

点击源码包名可查看 openRuyi 仓库中的 spec 文件。核对上游组件时，请查看其中的源码地址。

### KDE Frameworks 6

下表按 [KDE 官方 Tier 目录](https://api.kde.org/#tier-0) 分组。目录中未列出的组件，可查看目标版本源码中 `metainfo.yaml` 的 `tier` 或 `subgroup` 字段。例如，[`qqc2-desktop-style`](https://invent.kde.org/frameworks/qqc2-desktop-style/-/blob/v6.32.0/metainfo.yaml) 属于 Tier 3。

#### Tier 0

| openRuyi 源码包 | 上游组件 |
| --- | --- |
| [`kf6-extra-cmake-modules`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-extra-cmake-modules/kf6-extra-cmake-modules.spec) | `extra-cmake-modules` |

#### Tier 1

| openRuyi 源码包 | 上游组件 |
| --- | --- |
| [`kf6-attica`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-attica/kf6-attica.spec) | `attica` |
| [`kf6-bluez-qt`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-bluez-qt/kf6-bluez-qt.spec) | `bluez-qt` |
| [`kf6-breeze-icons`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-breeze-icons/kf6-breeze-icons.spec) | `breeze-icons` |
| [`kf6-karchive`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-karchive/kf6-karchive.spec) | `karchive` |
| [`kf6-kcodecs`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kcodecs/kf6-kcodecs.spec) | `kcodecs` |
| [`kf6-kconfig`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kconfig/kf6-kconfig.spec) | `kconfig` |
| [`kf6-kcoreaddons`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kcoreaddons/kf6-kcoreaddons.spec) | `kcoreaddons` |
| [`kf6-kdbusaddons`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kdbusaddons/kf6-kdbusaddons.spec) | `kdbusaddons` |
| [`kf6-kdnssd`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kdnssd/kf6-kdnssd.spec) | `kdnssd` |
| [`kf6-kglobalaccel`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kglobalaccel/kf6-kglobalaccel.spec) | `kglobalaccel` |
| [`kf6-kguiaddons`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kguiaddons/kf6-kguiaddons.spec) | `kguiaddons` |
| [`kf6-kholidays`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kholidays/kf6-kholidays.spec) | `kholidays` |
| [`kf6-ki18n`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-ki18n/kf6-ki18n.spec) | `ki18n` |
| [`kf6-kidletime`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kidletime/kf6-kidletime.spec) | `kidletime` |
| [`kf6-kirigami`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kirigami/kf6-kirigami.spec) | `kirigami` |
| [`kf6-kitemmodels`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kitemmodels/kf6-kitemmodels.spec) | `kitemmodels` |
| [`kf6-kitemviews`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kitemviews/kf6-kitemviews.spec) | `kitemviews` |
| [`kf6-kquickcharts`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kquickcharts/kf6-kquickcharts.spec) | `kquickcharts` |
| [`kf6-kuserfeedback`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kuserfeedback/kf6-kuserfeedback.spec) | `kuserfeedback` |
| [`kf6-kwidgetsaddons`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kwidgetsaddons/kf6-kwidgetsaddons.spec) | `kwidgetsaddons` |
| [`kf6-kwindowsystem`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kwindowsystem/kf6-kwindowsystem.spec) | `kwindowsystem` |
| [`kf6-modemmanager-qt`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-modemmanager-qt/kf6-modemmanager-qt.spec) | `modemmanager-qt` |
| [`kf6-networkmanager-qt`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-networkmanager-qt/kf6-networkmanager-qt.spec) | `networkmanager-qt` |
| [`kf6-prison`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-prison/kf6-prison.spec) | `prison` |
| [`kf6-solid`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-solid/kf6-solid.spec) | `solid` |
| [`kf6-sonnet`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-sonnet/kf6-sonnet.spec) | `sonnet` |
| [`kf6-syntax-highlighting`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-syntax-highlighting/kf6-syntax-highlighting.spec) | `syntax-highlighting` |
| [`kf6-threadweaver`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-threadweaver/kf6-threadweaver.spec) | `threadweaver` |

#### Tier 2

| openRuyi 源码包 | 上游组件 |
| --- | --- |
| [`kf6-kauth`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kauth/kf6-kauth.spec) | `kauth` |
| [`kf6-kcolorscheme`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kcolorscheme/kf6-kcolorscheme.spec) | `kcolorscheme` |
| [`kf6-kcompletion`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kcompletion/kf6-kcompletion.spec) | `kcompletion` |
| [`kf6-kcrash`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kcrash/kf6-kcrash.spec) | `kcrash` |
| [`kf6-kdeclarative`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kdeclarative/kf6-kdeclarative.spec) | `kdeclarative` |
| [`kf6-kdoctools`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kdoctools/kf6-kdoctools.spec) | `kdoctools` |
| [`kf6-kfilemetadata`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kfilemetadata/kf6-kfilemetadata.spec) | `kfilemetadata` |
| [`kf6-kimageformats`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kimageformats/kf6-kimageformats.spec) | `kimageformats` |
| [`kf6-knotifications`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-knotifications/kf6-knotifications.spec) | `knotifications` |
| [`kf6-kpackage`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kpackage/kf6-kpackage.spec) | `kpackage` |
| [`kf6-kpty`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kpty/kf6-kpty.spec) | `kpty` |
| [`kf6-kservice`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kservice/kf6-kservice.spec) | `kservice` |
| [`kf6-kstatusnotifieritem`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kstatusnotifieritem/kf6-kstatusnotifieritem.spec) | `kstatusnotifieritem` |
| [`kf6-kunitconversion`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kunitconversion/kf6-kunitconversion.spec) | `kunitconversion` |
| [`kf6-syndication`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-syndication/kf6-syndication.spec) | `syndication` |

#### Tier 3

| openRuyi 源码包 | 上游组件 |
| --- | --- |
| [`kf6-baloo`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-baloo/kf6-baloo.spec) | `baloo` |
| [`kf6-kbookmarks`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kbookmarks/kf6-kbookmarks.spec) | `kbookmarks` |
| [`kf6-kcmutils`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kcmutils/kf6-kcmutils.spec) | `kcmutils` |
| [`kf6-kconfigwidgets`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kconfigwidgets/kf6-kconfigwidgets.spec) | `kconfigwidgets` |
| [`kf6-kded`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kded/kf6-kded.spec) | `kded` |
| [`kf6-kdesu`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kdesu/kf6-kdesu.spec) | `kdesu` |
| [`kf6-kiconthemes`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kiconthemes/kf6-kiconthemes.spec) | `kiconthemes` |
| [`kf6-kio`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kio/kf6-kio.spec) | `kio` |
| [`kf6-kjobwidgets`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kjobwidgets/kf6-kjobwidgets.spec) | `kjobwidgets` |
| [`kf6-knewstuff`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-knewstuff/kf6-knewstuff.spec) | `knewstuff` |
| [`kf6-knotifyconfig`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-knotifyconfig/kf6-knotifyconfig.spec) | `knotifyconfig` |
| [`kf6-kparts`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kparts/kf6-kparts.spec) | `kparts` |
| [`kf6-krunner`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-krunner/kf6-krunner.spec) | `krunner` |
| [`kf6-ksvg`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-ksvg/kf6-ksvg.spec) | `ksvg` |
| [`kf6-ktexteditor`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-ktexteditor/kf6-ktexteditor.spec) | `ktexteditor` |
| [`kf6-ktextwidgets`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-ktextwidgets/kf6-ktextwidgets.spec) | `ktextwidgets` |
| [`kf6-kwallet`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kwallet/kf6-kwallet.spec) | `kwallet` |
| [`kf6-kxmlgui`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-kxmlgui/kf6-kxmlgui.spec) | `kxmlgui` |
| [`kf6-purpose`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-purpose/kf6-purpose.spec) | `purpose` |
| [`kf6-qqc2-desktop-style`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-qqc2-desktop-style/kf6-qqc2-desktop-style.spec) | `qqc2-desktop-style` |

#### Tier 4

| openRuyi 源码包 | 上游组件 |
| --- | --- |
| [`kf6-frameworkintegration`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-frameworkintegration/kf6-frameworkintegration.spec) | `frameworkintegration` |

### KDE Plasma

| openRuyi 源码包 | 上游组件 |
| --- | --- |
| [`bluedevil`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/bluedevil/bluedevil.spec) | `bluedevil` |
| [`breeze`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/breeze/breeze.spec) | `breeze` |
| [`discover`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/discover/discover.spec) | `discover` |
| [`kactivitymanagerd`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kactivitymanagerd/kactivitymanagerd.spec) | `kactivitymanagerd` |
| [`kde-cli-tools`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kde-cli-tools/kde-cli-tools.spec) | `kde-cli-tools` |
| [`kde-gtk-config`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kde-gtk-config/kde-gtk-config.spec) | `kde-gtk-config` |
| [`kdecoration`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kdecoration/kdecoration.spec) | `kdecoration` |
| [`kglobalacceld`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kglobalacceld/kglobalacceld.spec) | `kglobalacceld` |
| [`kinfocenter`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kinfocenter/kinfocenter.spec) | `kinfocenter` |
| [`kmenuedit`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kmenuedit/kmenuedit.spec) | `kmenuedit` |
| [`knighttime`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/knighttime/knighttime.spec) | `knighttime` |
| [`kpipewire`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kpipewire/kpipewire.spec) | `kpipewire` |
| [`kscreen`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kscreen/kscreen.spec) | `kscreen` |
| [`kscreenlocker`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kscreenlocker/kscreenlocker.spec) | `kscreenlocker` |
| [`ksystemstats`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/ksystemstats/ksystemstats.spec) | `ksystemstats` |
| [`kwayland6`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kwayland6/kwayland6.spec) | `kwayland` |
| [`kwin`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kwin/kwin.spec) | `kwin` |
| [`layer-shell-qt`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/layer-shell-qt/layer-shell-qt.spec) | `layer-shell-qt` |
| [`libkscreen`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/libkscreen/libkscreen.spec) | `libkscreen` |
| [`libksysguard`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/libksysguard/libksysguard.spec) | `libksysguard` |
| [`libplasma`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/libplasma/libplasma.spec) | `libplasma` |
| [`milou`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/milou/milou.spec) | `milou` |
| [`plasma-activities`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/plasma-activities/plasma-activities.spec) | `plasma-activities` |
| [`plasma-activities-stats`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/plasma-activities-stats/plasma-activities-stats.spec) | `plasma-activities-stats` |
| [`plasma-desktop`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/plasma-desktop/plasma-desktop.spec) | `plasma-desktop` |
| [`plasma-disks`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/plasma-disks/plasma-disks.spec) | `plasma-disks` |
| [`plasma-integration`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/plasma-integration/plasma-integration.spec) | `plasma-integration` |
| [`plasma-login-manager`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/plasma-login-manager/plasma-login-manager.spec) | `plasma-login-manager` |
| [`plasma-nm`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/plasma-nm/plasma-nm.spec) | `plasma-nm` |
| [`plasma-pa`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/plasma-pa/plasma-pa.spec) | `plasma-pa` |
| [`plasma-sdk`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/plasma-sdk/plasma-sdk.spec) | `plasma-sdk` |
| [`plasma-systemmonitor`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/plasma-systemmonitor/plasma-systemmonitor.spec) | `plasma-systemmonitor` |
| [`plasma-workspace`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/plasma-workspace/plasma-workspace.spec) | `plasma-workspace` |
| [`plasma5support`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/plasma5support/plasma5support.spec) | `plasma5support` |
| [`polkit-kde-agent-1`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/polkit-kde-agent-1/polkit-kde-agent-1.spec) | `polkit-kde-agent-1` |
| [`powerdevil`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/powerdevil/powerdevil.spec) | `powerdevil` |
| [`qqc2-breeze-style`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/qqc2-breeze-style/qqc2-breeze-style.spec) | `qqc2-breeze-style` |
| [`sddm-kcm`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/sddm-kcm/sddm-kcm.spec) | `sddm-kcm` |
| [`systemsettings`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/systemsettings/systemsettings.spec) | `systemsettings` |
| [`union`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/union/union.spec) | `union` |
| [`xdg-desktop-portal-kde`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/xdg-desktop-portal-kde/xdg-desktop-portal-kde.spec) | `xdg-desktop-portal-kde` |

### KDE Gear

| openRuyi 源码包 | 上游组件 |
| --- | --- |
| [`baloo-widgets`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/baloo-widgets/baloo-widgets.spec) | `baloo-widgets` |
| [`dolphin`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/dolphin/dolphin.spec) | `dolphin` |
| [`dolphin-plugins`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/dolphin-plugins/dolphin-plugins.spec) | `dolphin-plugins` |
| [`falkon`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/falkon/falkon.spec) | `falkon` |
| [`kaccounts-integration`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kaccounts-integration/kaccounts-integration.spec) | `kaccounts-integration` |
| [`kaccounts-providers`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kaccounts-providers/kaccounts-providers.spec) | `kaccounts-providers` |
| [`kate`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kate/kate.spec) | `kate` |
| [`kdialog`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kdialog/kdialog.spec) | `kdialog` |
| [`kio-extras`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kio-extras/kio-extras.spec) | `kio-extras` |
| [`konqueror`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/konqueror/konqueror.spec) | `konqueror` |
| [`konsole`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/konsole/konsole.spec) | `konsole` |
| [`kpmcore`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kpmcore/kpmcore.spec) | `kpmcore` |
| [`libkexiv2`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/libkexiv2/libkexiv2.spec) | `libkexiv2` |
| [`signon-kwallet-extension`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/signon-kwallet-extension/signon-kwallet-extension.spec) | `signon-kwallet-extension` |
