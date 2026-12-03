# DeepSeek Harness Linux Desktop — our 0.4.3 refactor

This branch replaces the earlier thin Electron shell with a fork of the official
DeepSeek Harness desktop application, ported to Linux.

- Upstream: https://github.com/deepseek-ai/deepseek-harness
- Upstream commit: `841f76d3c51966375ebed9b25512ebce4ac02079` (`dsh-v0.2.3-alpha.3`)
- Upstream desktop version: `0.2.3-alpha.3`
- Our milestone: `0.4.3-linux`

## What is included

- Official Electron 44.11 shell, `dsh-app://app` transport, bundled dsh runtime,
  Electron-Node Host, primary runtime, and frame-forwarding receivers.
- Linux x64 build target and `linux-unpacked`, AppImage and deb packaging.
- Frameless 40px titlebar + three-zone sidebar + dark artwork theme.
- Frameless dark welcome/login window.
- Linux tray, close-to-background, first-close notice and relaunch recovery.
- Settings-driven theme/zones/background from
  `~/.config/DeepSeek Harness/desktop-settings.json`.
- Desktop settings window with colors, labels, background preset and
  login autostart toggle (XDG `~/.config/autostart/deepseek-harness.desktop`).
- Plugin manager toolbar has a one-click "update all" button for every
  registry plugin whose version check offers a newer one; a failed update
  keeps its own retry dialog and frees the toolbar.
- Platform (usage / top-up) overlay keeps its return bar below the Linux
  40px titlebar (`html[data-dsh-desktop-titlebar]` mark + overlay padding).
- Linux packages use `asar: false` because the Desktop Host is spawned as a
  plain Node child that cannot resolve modules inside an asar archive. The
  desktop/autostart entries also carry `--no-sandbox` on this target.
- `desktop-publisher` target schemas accept `linux-x64`; `prepare-runtime.ts`
  prefers a locally cached Electron zip so packaging works offline.

## Build

```sh
pnpm install --frozen-lockfile
pnpm run build:artifacts
pnpm --filter @deepseek-ai/dsh-desktop exec tsx scripts/package-target.ts linux-x64 --unsigned
```

## Known limits

- Unsigned builds; no update feed.
- Linux release packaging is a fork-only extension; upstream releases target
  macOS/Windows.
- `--no-sandbox` is used because the installed path contains a space and
  Electron's SUID zygote path truncates on this host.
- `prototype-ui.js` remains a static fallback; the primary UI is settings-driven.
