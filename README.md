# 📸 Better Screenshot for OBS Studio

Take screenshots of your OBS program output as PNG, JPG or WebP, with the quality, folder and file name you
choose. Copy them to the clipboard or send them straight to Discord, all from one hotkey.

## Video

[![Better Screenshot for OBS Studio on YouTube](https://img.youtube.com/vi/-xYQDdWBbwc/hqdefault.jpg)](https://www.youtube.com/watch?v=-xYQDdWBbwc)

The video shows an earlier version. Since then the plugin captures directly from the OBS renderer, the settings
moved into one dialog under **Tools → Better Screenshot**, and file names can include the game you are playing
(see [File names](#file-names)).

## Features

- **Straight from the program output**: the screenshot is rendered by OBS itself, with no temporary file and
  without freezing the OBS window.
- **PNG, JPG or WebP**, with a quality setting (1–100) for JPG and WebP.
- **Save where you want**: a folder of your choice or the OBS recording folder.
- **Game name in the file name**: `%TITLE`, `%EXECUTABLE`, `%SCENE` and `%COLLECTION` (new in 1.4.0).
- **Copy to the clipboard**, ready to paste anywhere.
- **Discord webhook upload**, with an optional message and its own image format.
- **One hotkey** for everything, set in OBS's hotkey settings.
- **One set of settings** shared by all your profiles and scene collections. Settings from 1.2.x are imported
  automatically.
- Available in English, Spanish and Romanian.

## Requirements

- OBS Studio **33.0.0 or newer** (plugin 1.3.0 and later).
- For OBS Studio 31.x or 32.x, use plugin release 1.2.3.

## Installation

Download the file for your system from the [releases page](https://github.com/mmlTools/better-screenshot/releases).

### Windows

Extract the release zip into the OBS Studio plugin folder:

```
C:\ProgramData\obs-studio\plugins\
```

You should end up with:

```
C:\ProgramData\obs-studio\plugins\better-screenshot\better-screenshot.dll
C:\ProgramData\obs-studio\plugins\better-screenshot\data\locale\*.ini
C:\ProgramData\obs-studio\plugins\better-screenshot\tls\qschannelbackend.dll
```

Portable OBS: extract into `<OBS folder>\plugins\` instead.

If an older version was installed into `C:\Program Files\obs-studio\obs-plugins\64bit\`, delete
`better-screenshot.dll`, `better-screenshot.pdb`, the `tls\` folder and `data\obs-plugins\better-screenshot\`
from there. OBS 33 marks that location as "Legacy" in the Plugin Manager, and OBS 34 will stop loading plugins
from it.

### macOS

Run the `.pkg`. It installs `better-screenshot.plugin` into
`~/Library/Application Support/obs-studio/plugins/`.

### Linux (Ubuntu 26.04)

Install the `.deb`. It installs the module into `/usr/lib/<arch>/obs-modules/plugins/` and its data into
`/usr/share/obs/obs-modules/plugins/better-screenshot/`.

Then restart OBS. The plugin appears under **Tools → Better Screenshot**.

## Usage

1. Open **File → Settings → Hotkeys** and set a key for **Better Screenshot: Capture Screenshot**.
2. Open **Tools → Better Screenshot** and choose what happens to each screenshot (see below).
3. Press the hotkey. If something goes wrong, for example the folder can't be written to, a warning tells you
   why. Successful screenshots are noted in the OBS log.

### Settings

**Capture**

- **Image format**: PNG (lossless, large), JPG or WebP (much smaller). Only the formats your OBS can write are
  listed.
- **Quality**: compression for JPG and WebP, from 1 to 100.
- **Copy the screenshot to the clipboard**.

**Local save**

- **Save image locally**: turn saving to disk on or off.
- **Use the OBS recording folder**: save next to your recordings (the folder set under Settings → Output), or
  pick your own **Folder**.
- **Filename prefix**: text and variables placed before the date and time (see [File names](#file-names)).

**Discord webhook**

- **Webhook URL**: leave it empty to turn uploads off.
- **Use a separate image format for the webhook**: for example, keep a PNG on disk and send a small JPG to
  Discord.
- **Message**: optional text sent with the screenshot.

### File names

A screenshot is named `<prefix> <date and time>.<format>`. The date and time follow your OBS setting under
**Settings → Advanced → Recording → Filename Formatting**. Existing files are not overwritten unless that
setting allows it; a number is added instead.

The prefix can contain these variables:

| Variable      | Replaced with                                  | Example result                          |
| ------------- | ---------------------------------------------- | --------------------------------------- |
| `%TITLE`      | The window title of the captured game          | `ELDEN RING 2026-12-07 21-30-00.png`    |
| `%EXECUTABLE` | The game's program file                        | `eldenring.exe 2026-12-07 21-30-00.png` |
| `%SCENE`      | The current program scene                      | `Gameplay 2026-12-07 21-30-00.png`      |
| `%COLLECTION` | The current scene collection                   | `Streaming 2026-12-07 21-30-00.png`     |

Mix them with your own text, for example `Screenshot %TITLE` or `%SCENE - %TITLE`.

- The game comes from the **Game Capture** or **Window Capture** visible in the program output when you take
  the screenshot. If both are visible, the Game Capture wins.
- If nothing is being captured, the variable is left out and the rest of the name stays.
- Characters that are not allowed in file names become `_`, and long titles are shortened to 80 characters.
- The Discord upload uses the same name.
- The variables have the same names as in the [Record Rename](https://github.com/exeldro/obs-record-rename)
  plugin, so recordings and screenshots can be named alike.
- `%TITLE` and `%EXECUTABLE` work with the Windows Game and Window Capture. On Linux, `%TITLE` works with
  Window Capture (Xcomposite) and `%EXECUTABLE` gives the window class. macOS capture sources do not report a
  window, so both stay empty there.

### Discord webhook setup

In Discord, open **Server Settings → Integrations → Webhooks → New Webhook**, choose the channel, then
**Copy Webhook URL** and paste it into the plugin settings. The URL must start with `https://`.

On Windows, the secure connection Discord requires uses `tls\qschannelbackend.dll`, which is included in the
release zip. Keep it in the `tls` folder next to `better-screenshot.dll`.

## Why use it

OBS's built-in screenshot only saves PNG, which gets large fast:

| 4K screenshot | Typical size |
| ------------- | ------------ |
| PNG           | 8–15 MB      |
| WebP          | 0.5–2 MB     |

Better Screenshot lets you compress, name and share screenshots without leaving OBS.

## Troubleshooting

- **"TLS is not available"** when sending to Discord (Windows): the `tls` folder is missing next to
  `better-screenshot.dll`. Extract the full release zip again.
- **`%TITLE` stays empty**: make sure the Game or Window Capture is in the scene that is live in the program
  output (not only in preview) and is showing the game.
- **Where are the settings stored?** In OBS's plugin config folder, on Windows
  `%APPDATA%\obs-studio\plugin_config\better-screenshot\settings.json`.

## Development

Built on the [OBS plugin template](https://github.com/obsproject/obs-plugintemplate). The project-specific
quirks:

- In the template, `build-aux/run-clang-format`, `run-gersemi` and `run-swift-format` are symlinks to
  `.run-format.zsh`. Git on Windows writes symlinks as text files, and once those were committed CI failed with
  `.run-format.zsh: not found`. Here they are small shell scripts that run `.run-format.zsh` with the right
  formatter instead, so do not replace them with the template's symlinks.
- OBS itself is built without warnings-as-errors (see `cmake/common/buildspec_common.cmake`), because newer
  MSVC versions reject code in released OBS versions. The plugin's own code still builds with warnings as
  errors.
- Line endings of the Unix scripts are pinned to LF in `.gitattributes`. If the CI scripts lose their
  executable bit after a commit from Windows, restore it:

```bash
git update-index --chmod=+x \
  .github/scripts/build-macos .github/scripts/build-ubuntu \
  .github/scripts/package-macos .github/scripts/package-ubuntu \
  .github/scripts/utils.zsh/* \
  build-aux/.run-format.zsh build-aux/run-clang-format build-aux/run-gersemi build-aux/run-swift-format \
  build-aux/.functions/*
```
