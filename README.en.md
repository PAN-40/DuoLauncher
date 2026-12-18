# DuoLauncher · Dual-Screen Launcher

**A dual-screen home launcher made for the Retroid Pocket Duo: both screens become one desktop, with a continuous dual-screen wallpaper built in.**

- Device: Retroid Pocket Duo (Android 16)
- Screens: upper 1920×1080 · lower 1280×960
- Current version: v15.4 (based on Nova Launcher 8.1.6 dual-screen edition, with duoWallpaper built in)

## About

DuoLauncher builds on the mature Nova Launcher dual-screen edition to make full use of both screens on the Retroid Pocket Duo:

- **The upper screen is a real desktop**: put frequently used apps, folders and widgets on it—not just a wallpaper and a row of icons.
- **Dual-screen wallpaper included**: the continuous dual-screen wallpaper from duoWallpaper is built into the launcher, so no separate wallpaper app is needed.
- **Everything you know from Nova**: the lower screen keeps the familiar home screen, app drawer, icon packs, folders and settings.

## What You Can Do

### Both Screens, One Desktop

- **Lower screen**: the full Nova experience—app drawer, icon packs, home grid, folders, hidden apps, icon editing and more.
- **Upper screen**: a dedicated upper desktop whose icon size, grid columns and spacing follow the lower screen's settings, so both screens look like one desktop.
- Upper icons show app labels and work with icon packs.

### Send Apps to the Upper Screen

- Long-press any app on the lower screen and choose **“Send to upper screen”** to place its icon on the upper desktop.
- Long-press an icon on the upper screen to view app info, pick a widget, or remove it.

### Choose Which Screen to Open Apps On

- Tap any regular app icon on the lower screen to open a centered dialog with just **“Open on upper screen”** and **“Open on lower screen”**.
- Tick **“Remember this app's choice”** to remember the choice per app; the next tap opens the app directly on that screen without asking again.
- To choose again, long-press the app → **“Reset app choice”**; the next tap shows the dialog again.
- The dialog has a light fade/scale/slide transition.
- This first version applies to regular app icons only; shortcuts and launches that already target a screen (upper-screen icons, Send to upper screen) are unaffected.

### Widgets on the Upper Screen

- Long-press a widget on the upper screen to **edit, resize, move or remove** it.
- Long-press a widget on the lower screen to **send it to the upper screen**.
- The upper screen's Widgets menu lets you pick widgets already available on the lower screen and add them to the upper screen.

### Continuous Dual-Screen Wallpaper

- Long-press empty space on the lower screen → edit mode → **Wallpaper** to open the built-in dual-screen wallpaper tool.
- Two modes are available: **Single image / Dual image**:
  - **Single image**: one picture is spread across both screens, with linked/separate adjustment, gap safe area and reset.
  - **Dual image**: pick a picture for the upper screen and another for the lower screen, then zoom and pan each independently.
- Supports full-screen preview and set wallpaper. The first time you apply it, choose **Home screen** in the system dialog.
- Tapping **Exit** returns straight to the home screen and leaves Nova edit mode, so the app drawer works normally afterwards.
- **Restore last wallpaper**: if the launcher process was killed and the live wallpaper temporarily fell back, tap once to restore it without choosing the image again.

### Small Fixes

- **Icon editing fixed**: editing an app icon on the lower screen crops only the icon and no longer jumps to the wallpaper editor.
- **No accidental wallpaper entry**: the long-press-on-upper-empty-space shortcut to the wallpaper editor has been removed; wallpaper is always configured from the lower screen.
- **Cleaner UI**: the built-in wallpaper tool drops the About page and image export, with a tidier button layout.
- **Built in**: no need to install duoWallpaper separately.

### Standalone duoWallpaper

- The standalone wallpaper app is also updated to v1.15 with the same Single/Dual image modes and UI fixes (Exit button display, Exit to home, About/export removed).
- Its APK is provided alongside this project's Release for anyone who wants it.

## Tips

1. After installing, set DuoLauncher as the default Home app.
2. Upper-screen icons and widgets are stored separately; if launcher data is cleared, send them from the lower screen again.
3. After an app update or force-stop, the live wallpaper may fall back to the system static wallpaper—open the wallpaper editor and tap “Restore last wallpaper”.
4. This version is tuned for the Retroid Pocket Duo (Android 16); other dual-screen devices are untested.

## Screenshots

| Upper screen | Lower screen |
| --- | --- |
| ![Upper waiting](docs/screenshots/upper-welcome.png) | ![Lower picker](docs/screenshots/lower-welcome.png) |
| ![Upper preview](docs/screenshots/upper-preview.png) | ![Lower editor](docs/screenshots/lower-editor.png) |

## Credits

The dual-screen wallpaper feature comes from [duoWallpaper](https://github.com/yrq-github/duoWallpaper) by [@yrq-github](https://github.com/yrq-github). DuoLauncher is based on the community dual-screen edition of [Nova Launcher](https://novalauncher.com/). Thanks to the original authors, and to everyone who tested and gave feedback.
