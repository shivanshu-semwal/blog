---
title: "Separating Sway and KDE Environment Variables with UWSM"
layout: post
tags:
  - fedora
  - sway
  - kde
  - uwsm
  - wayland
description: "Use UWSM's compositor-specific environment file to apply Sway variables only during a Sway session."
---

Environment variables are not always meant to affect every desktop session. For example, `QT_QPA_PLATFORMTHEME=qt6ct` may be useful for an independently themed Sway session, but setting it globally can also affect KDE applications or make them use the wrong Qt theme.

UWSM can solve this by loading an environment file only for one Wayland compositor and cleaning those variables up when the session ends.

## The Sway-specific environment file

Create the UWSM environment file for Sway:

```bash
mkdir -p ~/.config/uwsm
$EDITOR ~/.config/uwsm/env-sway
```

Use the following values:

```bash
export MOZ_ENABLE_WAYLAND=1
export XDG_MENU_PREFIX=plasma-
export QT_QPA_PLATFORMTHEME=qt6ct
```

My current file can be displayed from its UWSM entry with:

```bash
uwsm cat env-sway
```

It prints:

```text
export MOZ_ENABLE_WAYLAND=1
export XDG_MENU_PREFIX=plasma-
export QT_QPA_PLATFORMTHEME=qt6ct
```

Only the Sway session reads `env-sway`. KDE does not inherit these exports from UWSM when it is started as a separate session, so KDE can continue using its own Qt platform theme.

The environment is also session-scoped: UWSM exports the variables during Sway startup and cleans them up when the graphical session ends. This avoids leaving Sway-only variables in the long-lived user session.

Do not place these exports in global shell startup files such as `~/.bashrc`, `/etc/environment`, or a general UWSM `env` file. Those locations can apply the Qt theme to both KDE and Sway, preventing the sessions from remaining visually independent.

## Start Sway through UWSM

Fedora provides a desktop entry for this:

```text
/usr/share/wayland-sessions/sway-uwsm.desktop
```

Its contents are:

```ini
[Desktop Entry]
Name=Sway (uwsm-managed)
Comment=An i3-compatible Wayland compositor managed by uwsm
Exec=uwsm start -- sway.desktop
DesktopNames=sway
Type=Application
```

Select **Sway (uwsm-managed)** in the display manager instead of the plain **Sway** entry. The UWSM entry:

1. Starts Sway in a managed systemd session.
2. Loads `~/.config/uwsm/env-sway`.
3. Exports the resulting environment to systemd and D-Bus.
4. Unsets the session-specific variables when you log out.

The plain `sway.desktop` entry starts Sway directly and does not provide this UWSM session boundary.

## Verify the separation

Inside a UWSM-managed Sway session:

```bash
printf '%s\n' "$MOZ_ENABLE_WAYLAND"
printf '%s\n' "$XDG_MENU_PREFIX"
printf '%s\n' "$QT_QPA_PLATFORMTHEME"
systemctl --user show-environment |
  rg 'MOZ_ENABLE_WAYLAND|XDG_MENU_PREFIX|QT_QPA_PLATFORMTHEME'
```

The variables should be present in Sway and available to applications launched through systemd.

After logging out of Sway and starting KDE, check the theme in KDE and verify that the session is not inheriting Sway's `QT_QPA_PLATFORMTHEME` override. KDE should use its normal Qt platform theme configuration instead.
