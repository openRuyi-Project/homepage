---
id: kdepackageupgrades
title: KDE Package Upgrade Rules
description: How to upgrade openRuyi KDE packages together and request approval for exceptions.
slug: /guide/packaging-guidelines/KDEPackageUpgrades
toc_max_heading_level: 4
---

# KDE Package Upgrade Rules

These rules apply only to openRuyi KDE. There is currently no equivalent requirement for labwc.

## Upgrade packages by release series

**Upgrade all packages that openRuyi ships in a given release series together and keep their upstream versions identical.** You must get approval from the desktop team before upgrading only part of a series or holding back individual packages during a series upgrade.

Compare the [`Version` field](/docs/guide/packaging-guidelines/Versioning) in each RPM spec file, including the patch version. The downstream `Release` number may differ between packages.

Before upgrading, find the target release in [KDE’s source lists](https://invent.kde.org/websites/kde-org/-/tree/master/content/info/sources). Match the upstream component names against the package lists below. Check for components that have been added, removed, renamed, or moved to another series.

| Release series | openRuyi source packages | Upstream list filename |
| --- | ---: | --- |
| [KDE Frameworks 6](#kde-frameworks-6) | 65 | `source-kf-<version>.html` |
| [KDE Plasma](#kde-plasma) | 41 | `source-plasma-<version>.html` |
| [KDE Gear](#kde-gear) | 14 | `source-releases-<version>.html` |

Package prefixes alone can be misleading. For example, `plasma-wayland-protocols` is released independently and does not need to match the Plasma version.

[KDE Frameworks tiers](https://develop.kde.org/products/frameworks/#organization) describe compile-time dependencies between frameworks. Use them to plan the build order, but upgrade all tiers together. For example, when upgrading `kf6-kconfig` (Tier 1), also upgrade `kf6-kcrash` (Tier 2), `kf6-kio` (Tier 3), and the rest of the series.

## Upgrade order

**KDE Frameworks → KDE Plasma**. Complete the Frameworks upgrade before starting the Plasma upgrade.

**KDE Gear can be upgraded at any time.** All packages in the Gear series must still be upgraded together.

## Approval for exceptions

If you need to upgrade or hold back individual packages, list the affected packages, their current and target versions, and the reason for the exception in the Pull Request. **The desktop team must review and explicitly approve the exception before the change can be merged.**

For example, you need approval to upgrade only `kwin` or to keep `kwin` at its current version while upgrading the rest of Plasma.

## Packages by release series

These lists may lag behind new additions to openRuyi, so check the repository against the upstream release list before upgrading.

Each source package name links to its spec file in the openRuyi repository. Check the source URL in that file to confirm the upstream component.

### KDE Frameworks 6

The tables follow the [KDE Frameworks tier list](https://api.kde.org/#tier-0). For components missing from that list, check the `tier` or `subgroup` field in `metainfo.yaml` for the target release. For example, [`qqc2-desktop-style`](https://invent.kde.org/frameworks/qqc2-desktop-style/-/blob/v6.32.0/metainfo.yaml) belongs to Tier 3.

#### Tier 0

| openRuyi source package | Upstream component |
| --- | --- |
| [`kf6-extra-cmake-modules`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-extra-cmake-modules/kf6-extra-cmake-modules.spec) | `extra-cmake-modules` |

#### Tier 1

| openRuyi source package | Upstream component |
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

| openRuyi source package | Upstream component |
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

| openRuyi source package | Upstream component |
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

| openRuyi source package | Upstream component |
| --- | --- |
| [`kf6-frameworkintegration`](https://github.com/openRuyi-Project/openRuyi/blob/main/SPECS/kf6-frameworkintegration/kf6-frameworkintegration.spec) | `frameworkintegration` |

### KDE Plasma

| openRuyi source package | Upstream component |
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

| openRuyi source package | Upstream component |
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
