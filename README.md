<p align="center">
  <img src="icon.png" alt="Genesis icon" width="160">
</p>

<h1 align="center">Genesis</h1>

<p align="center"><em>Your setup, your settings, and your updates, all looked after by one tiny launcher.</em></p>

<p align="center">
  <a href="https://github.com/Treesftw/Genesis/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/Treesftw/Genesis?v=76&amp;style=for-the-badge&amp;color=EE3E8C&amp;logo=github&amp;logoColor=white" height="34"></a>
  <br>
  <img alt="Platform: Windows 10 and 11" src="https://img.shields.io/badge/Windows-10%20%2F%2011-2F80ED?style=for-the-badge" height="24">
  &nbsp;
  <img alt="Single file, no installer" src="https://img.shields.io/badge/Single%20EXE-No%20installer-12A594?style=for-the-badge" height="24">
  &nbsp;
  <img alt="Signed and verified updates" src="https://img.shields.io/badge/Updates-Signed%20%26%20verified-C77D1F?style=for-the-badge" height="24">
</p>

<p align="center">
  Genesis is a single-file launcher for people who already have the supported program.<br>
  It sets everything up, keeps the pack current, backs up your data, and updates itself.<br>
  <strong>No installer, and nothing to configure by hand.</strong>
</p>

<p align="center"><em>No program files are included, so you will need your own copy of the supported program.</em></p>

## Features

- Press **PLAY** and you're in. The button reads STARTING until the game window appears, then RUNNING with your session timer. STOP is always there.
- First run does the work itself: it converts the game, prepares the texture packs, and applies the shipped PS5 Pro defaults. Your old settings file stays next to them as `lmb.toml.pre-native.bak`.
- Everything adjustable is in the Settings tab: display mode, resolution, frame rate, performance preset, streaming budget, shader warm-up, button prompts, DLC licenses, and mouse and keyboard on or off.
- Mouse and keyboard is handled by [JF PC Native Controls](https://git.gtahub.st/jfmmm/jf-pc-native-controls) (GPL-3.0-or-later). Your keys survive updates.
- Updates are signed and automatic. Genesis checks on launch and while it stays open, verifies before it replaces anything, and restarts into the new version. The carried engine updates along with the app, and a short popup shows what changed.
- Backups are taken around your sessions, and the Restore tab can reinstall any published build.
- The engine travels inside the exe, so first-time setup also works offline.
- Need to fix something? Verify and Repair are one click each, the shader cache can be cleared from the app, and a diagnostic report can be copied when you need help.

## Getting started

1. Download **`Genesis.exe`** from the [latest release](https://github.com/Treesftw/Genesis/releases/latest). That single file is the whole app.
2. Run it. First-run setup finds your folders or asks where they are, then prepares everything (this can take a few minutes the first time).
3. Press **PLAY**.

**Requirements:** Windows 10/11 (64-bit), your own copy of the supported program, and the [WebView2 runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2) (already on Windows 11).

**Verify your download:** every release includes `SHA256SUMS.txt` beside the exe.

## Good to know

- Downloads are verified before anything is extracted. If Windows Security blocks a file, Genesis stops and points you there. It never disables your antivirus or restores quarantined files for you.
- Your saves and settings are kept through updates and repairs.
- Paths are found automatically and can be changed in Settings. Genesis can also start with Windows, start in the tray, and choose what happens when you close it.
- Coming from an older copy? Replace your `Genesis.exe` with the download above once. After that, updates arrive inside the app.

## Credits

- Engine: open-source, GPL-3.0-or-later.
- Mouse and keyboard: [JF PC Native Controls](https://git.gtahub.st/jfmmm/jf-pc-native-controls), GPL-3.0-or-later.

---

<p align="center"><em>Set it up once, then just press PLAY.</em></p>
