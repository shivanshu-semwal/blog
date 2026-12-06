---
title: "Linux Desktop Themes: How They Work on Xorg and Wayland"
layout: post
tags:
  - linux
  - themes
  - gnome
  - kde
  - xorg
  - wayland
description: "A practical guide to Linux desktop themes, how GTK and Qt styling works, and how to customize current GNOME and KDE Plasma on Xorg or Wayland."
---

A Linux desktop theme can change the colors and appearance of application controls, window borders, icons, cursors, panels, and more. The exact result depends on which desktop environment and application toolkit you use. A theme is not a single system-wide skin, and changing from Xorg to Wayland does not by itself change how GTK or Qt themes work.

This guide explains the pieces involved, shows how to customize GNOME and KDE Plasma, and points out what differs between Xorg and Wayland. The latest upstream stable releases at the time of writing, **December 6, 2026**, are **GNOME 51** and **KDE Plasma 6.8**. Linux distributions may ship older versions or backport changes, so check your distribution's release notes too.

## What does a Linux theme change?

The word *theme* can refer to several independent settings:

| Theme or setting | What it changes |
| --- | --- |
| **GTK theme** | Controls supported visual elements in GTK applications, especially older GTK 3 apps. |
| **Qt application style** | Controls widgets and controls in Qt applications. KDE's Breeze style is a common example. |
| **Desktop or shell theme** | Styles desktop-specific parts such as panels, menus, and shell components. |
| **Color scheme** | Sets interface colors for applications and desktop components that honor it. |
| **Icon theme** | Changes application, file, and system icons. |
| **Cursor theme** | Changes the pointer shape and animation. |
| **Window decoration** | Changes title bars, borders, and window buttons where the window manager draws them. |
| **Wallpaper** | Changes the desktop background, not application controls. |

These settings are related, but one theme usually does not control every item in the table. An icon theme can work across several desktops, while a GNOME Shell theme is specific to GNOME. GTK and Qt are separate user-interface toolkits, so an application written with one does not automatically inherit every setting from the other.

## How themes work

Applications draw their own interface using a toolkit such as **GTK** or **Qt**. The toolkit reads its style, color, and icon preferences and uses them when drawing controls. The desktop environment provides settings panels and integration services that help applications discover those preferences.

The window manager or compositor has a different job: it manages windows, displays, and input. Depending on the desktop, it may also draw window decorations. A toolkit theme therefore cannot necessarily change a window border, desktop panel, or another toolkit's controls.

Themes also have to match the toolkit generation and the application. Many older themes target GTK 3, while modern GNOME apps commonly use GTK 4 and **libadwaita**. Libadwaita apps follow GNOME's own design choices and do not promise to support arbitrary third-party GTK themes. Similarly, Qt 5 and Qt 6 applications can behave differently, and a Plasma desktop theme is not the same thing as a Qt application style.

### Why Xorg and Wayland can behave differently

The display protocol affects how applications discover some desktop preferences, but it does not replace the toolkit's theme engine:

- In an **Xorg/X11** session, GTK 2 and GTK 3 can get settings such as the theme name through **XSETTINGS**. A desktop-specific settings service publishes these preferences for X11 applications. Some environments instead rely on toolkit configuration files, such as `~/.config/gtk-3.0/settings.ini`.
- In a **Wayland** session, there is no XSETTINGS selection mechanism. GTK 3 commonly reads its theme preference from GSettings, with configuration files available as a fallback. Portals can also communicate preferences such as light or dark color scheme to applications that support them.
- An **XWayland** program is still an X11 client, even though its window appears in a Wayland session. It may rely on the XSETTINGS provider supplied by the compositor's desktop environment.

This explains why a theme change may reach an app in one session but not another, especially in a lightweight desktop without a settings service. It also explains why GTK configuration files are not always authoritative: a value published by GSettings or XSETTINGS can take precedence.

### Preview a style in one application

For troubleshooting or a temporary preview, launch a program with an environment variable that applies only to that process:

```bash
env GTK_THEME=Adwaita:dark gtk4-demo
env QT_STYLE_OVERRIDE=Breeze some-qt-application
```

Replace the example program and style with ones installed on your system. These are toolkit-level overrides, not a way to restyle every application; the requested style must be available and supported by that toolkit and app. Avoid setting `GTK_THEME` or `QT_STYLE_OVERRIDE` globally as a first step, since it can bypass desktop integration or make applications look inconsistent.

Older GTK 2 programs use a different configuration format. `GTK2_RC_FILES` can point one program at a GTK 2 `gtkrc` file:

```bash
env GTK2_RC_FILES="$HOME/.gtkrc-2.0" pinta
```

GTK 2 is legacy software, and many current themes no longer include GTK 2 support. Use these per-application overrides mainly to diagnose or accommodate a specific older app; prefer the desktop's appearance settings for normal use.

Prefer your distribution's packages or a theme's documented installation method. If you install a theme manually for just your account, common locations are:

```text
~/.local/share/themes/   GTK themes and some desktop themes
~/.local/share/icons/    icon themes and cursor themes
```

The directory layout inside each theme matters. For example, a GTK theme should contain the expected GTK version directories; extracting an archive into the wrong nested folder can make it invisible to the settings tool. Avoid running an installer's commands as root unless you have checked what they do.

## GNOME 51: change the appearance

GNOME has built-in options for its supported appearance settings. Open **Settings → Appearance** to select the light or dark style and choose a wallpaper. GNOME's official help documents these controls.

For additional choices:

1. Install **GNOME Tweaks** using your distribution's software manager. Its **Appearance** section can select supported legacy GTK themes, icons, and cursors.
2. Install a theme into the user theme directory, such as `~/.local/share/themes/`, following that theme's instructions.
3. If you want to change GNOME Shell itself, use the **User Themes** extension from the GNOME Extensions site or app. Extensions must support the GNOME Shell version you are running.
4. Sign out and back in if an application or shell component does not reload the new style immediately.

GNOME's built-in light/dark preference is the most reliable way to switch modern GNOME applications between those styles. A legacy GTK theme may not affect GTK 4 or libadwaita applications, and forcing an unsupported style can produce inconsistent controls or reduce accessibility. Treat shell themes, GTK themes, and icon themes as separate options.

### GNOME on Xorg and Wayland

The Settings and Tweaks steps above are toolkit and desktop settings; they are not Xorg-only. They apply in a GNOME session whether it is running on Xorg or Wayland, provided the installed desktop and applications support the setting.

There are practical differences:

- In an **Xorg session**, GTK and Qt applications generally read their toolkit preferences directly from their desktop configuration. Older X11 programs may use their own configuration and may not respond to modern theme settings.
- In a **Wayland session**, native Wayland applications still use toolkit styling. Sandboxed applications and some toolkits may use **XDG Desktop Portal** settings to learn the preferred color scheme or other desktop preferences.
- An **XWayland** application is an X11 application running inside a Wayland session. It can still use its toolkit theme, but its integration depends on the application, toolkit, and desktop configuration.

GNOME versions and distribution session choices matter too: do not assume every system offering GNOME provides both an Xorg and a Wayland login session. Check the session selector on your distribution's login screen.

## KDE Plasma 6.8: change the appearance

Plasma exposes most of its appearance options in one place. Open **System Settings** and use the **Appearance & Style** section. Depending on the Plasma version, distribution, and installed components, the available pages include:

- **Global Theme** for a coordinated selection of desktop appearance settings.
- **Plasma Style** for panels, widgets, and other Plasma shell elements.
- **Application Style** for Qt application controls and related settings.
- **Colors & Themes** for color schemes, icons, cursors, and window decorations.

Select an installed theme, or use the page's **Get New…** option where available to browse downloadable items. Apply one category at a time if you want to understand which component it changes. A global theme may offer to change several settings together; review those choices before applying them.

Plasma also runs GTK applications. Configure their appearance through Plasma's GTK application-style settings when available, or through the GTK settings tool provided by your distribution. A Qt style does not restyle GTK applications, and a GTK theme does not restyle Plasma widgets.

### Plasma on Xorg and Wayland

Plasma's appearance settings work in both Xorg and Wayland sessions. Most differences are about how windows are managed, not how their Qt controls are themed:

- In **Plasma on Xorg**, KWin manages X11 windows and can draw their decorations. X11 applications may also have older, application-specific style settings.
- In **Plasma on Wayland**, KWin is the Wayland compositor and manages native Wayland windows. X11 applications can still run through XWayland.
- Native Wayland, XWayland, Qt, and GTK applications can each have slightly different integration behavior. If only one app ignores the desktop setting, check its toolkit and desktop integration before replacing the whole desktop theme.

Check your login screen's session menu to see which Plasma sessions your distribution provides.

## How to choose a theme safely

Before installing a theme, check which components it supports: GTK 3, GTK 4, GNOME Shell, Qt 5, Qt 6, Plasma, icons, cursors, or window decorations. Look at its maintenance status, compatibility notes, and installation instructions. A theme download site is a source of files, not a guarantee that a theme is secure, current, or compatible.

Change one category at a time and keep a way back to the default. If something becomes hard to read, use the desktop's appearance settings to restore the default theme, color scheme, and icons. Prefer themes with clear contrast and visible focus indicators, especially if you rely on keyboard navigation or accessibility features.

If a setting appears to do nothing, restart the affected application first. Some applications only read theme preferences when they start; others use a custom style or do not support the requested theme. Also check that the theme is installed in your home directory with the correct directory structure, and that it supports the app's toolkit version.

## Quick comparison

| Goal | GNOME | KDE Plasma |
| --- | --- | --- |
| Switch light/dark appearance | **Settings → Appearance** | **System Settings → Appearance & Style** or Global Theme |
| Change GTK application appearance | GNOME Settings/Tweaks, subject to app support | GTK application-style settings or a GTK settings tool |
| Change Qt application appearance | Qt apps use their own style settings | **Application Style** |
| Change the desktop shell | GNOME Shell extension/theme, with version compatibility | **Plasma Style** or **Global Theme** |
| Use the same theme session on Xorg or Wayland | Generally yes; app and portal support can differ | Generally yes; native Wayland and XWayland integration can differ |

## Further reading

- [GNOME 51 release notes](https://release.gnome.org/51/)
- [GNOME help: change the appearance of your desktop](https://help.gnome.org/gnome-help/look-background.html)
- [GNOME Tweaks](https://gitlab.gnome.org/GNOME/gnome-tweaks)
- [GNOME Shell Extensions: User Themes](https://extensions.gnome.org/extension/19/user-themes/)
- [KDE Plasma](https://kde.org/plasma-desktop/)
- [KDE Plasma 6.8 release announcement](https://kde.org/announcements/plasma/6/6.8.0/)
- [GTK](https://www.gtk.org/)
- [ArchWiki: GTK configuration and themes](https://wiki.archlinux.org/title/GTK)
- [ArchWiki: Qt configuration and themes](https://wiki.archlinux.org/title/Qt)
- [ArchWiki: Xsettingsd](https://wiki.archlinux.org/title/Xsettingsd)
- [ArchWiki: switching dark mode](https://wiki.archlinux.org/title/Dark_mode_switching)
- [XSETTINGS specification](https://www.freedesktop.org/wiki/Specifications/xsettings-spec/)
- [XDG Desktop Portal](https://flatpak.github.io/xdg-desktop-portal/)
- [Wayland project](https://wayland.freedesktop.org/)
- [X.Org Foundation](https://www.x.org/)
