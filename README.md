# TAI (Taskbar as an Island) for Windows 11

TAI transforms your Windows 11 taskbar into a smooth floating island: vertical-capsule task buttons and tray icons, a rounded island background, and WindowGlass-style frosted-glass popups (volume/brightness HUD, context menus, overflow flyout, tooltips and the input switcher).

**Author:** [fish-yps](https://github.com/fish-yps)

## Credits

This project builds on the work of three outstanding Windhawk creators:

- [**DarkionAvey**](https://github.com/DarkionAvey/windhawk-taskbar-centered-condensed) — author of the original TAI / windhawk-taskbar-centered-condensed, the base taskbar island layout mod.
- [**ramensoftware**](https://github.com/ramensoftware/windows-11-taskbar-styling-guide) — author of the Windows 11 Taskbar Styling Guide theme collection; the **WindowGlass** theme (frosted-glass taskbar, HUD and popup look) is taken from it.
- [**Michael Maltsev (m417z)**](https://github.com/m417z) — developer of the core [Taskbar Styler](https://github.com/m417z/my-windhawk-mods/blob/main/mods/windows-11-taskbar-styler.wh.cpp) mod.

TAI is a mix of the two, then improved: the XAML-driven styling of the originals was largely **abandoned** and the architecture was **rewritten** (custom composition-based rendering, a selector/matcher engine with parent-chain and visual-state support, a WindhawkBlur brush, and a XAML-diagnostics watcher for dynamically created popups). Only a small part still uses XAML.

## How to Install (Development Build)

> ⚠️ Disable any mods that affect taskbar height or taskbar icons — this mod already includes those features.

1. [Install Windhawk](https://windhawk.net/) if you haven't already.
2. Copy [`local@taskbar-dock-like.wh.cpp`](local@taskbar-dock-like.wh.cpp) into `C:\ProgramData\Windhawk\ModsSource\`.
3. Open **Windhawk** → the mod source → press **Compile** (Ctrl+Shift+F11).
4. Restart explorer so the new mod takes effect.
5. Tweak the settings to match your preference (taskbar height, icon size, capsule corners, glass parameters, etc.).

## Features (Windows 11 26H2)

- **Island taskbar** — task buttons and tray area share one floating, rounded island.
- **Vertical capsules** — all buttons (task icons, tray icons, control/notification centers, IME, overflow) get vertical capsule hover shapes.
- **WindowGlass glass** — the taskbar background itself uses the WindowGlass `$Glass` brush (blur 5, SystemChromeMedium tint at 0.7 opacity); popups (HUD, context menus, overflow flyout, tooltips, input switcher) get the matching rounded-corner glass.
- **Styler engine** — CSS-like selectors with parent chains, `*` wildcards and visual-state groups (ported subset of Taskbar Styler).

---

### A note from the author

This is my third project, combining work from three outstanding Windhawk creators, based on my real usage experience. Everything started when I updated my PC to Windows 26H2, which changed everything in the taskbar except the taskbar icons — that gave me the idea of mixing two mods together. I used AI to help me debug and fix bugs. I'm just a middle school student, so please don't be too hard on it.

By the way, I tried my best to add WindowGlass's Show Hidden Icons, but for some reason it never worked, so I removed it. If you can fix this, please contact me — I'll be very thankful.
