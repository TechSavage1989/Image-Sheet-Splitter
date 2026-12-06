<p align="center">
  <img src="docs/images/logo.png" width="112" alt="Image Sheet Splitter icon">
</p>

<h1 align="center">Image Sheet Splitter</h1>

<p align="center"><b>Split image sheets into individual PNG files using solid separator backgrounds.</b></p>

<p align="center">
  <a href="https://github.com/TechSavageWorks/Image-Sheet-Splitter/releases/latest"><img src="https://img.shields.io/github/v/release/TechSavageWorks/Image-Sheet-Splitter?label=latest&color=1765c5" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0b1f43" alt="Windows 10 and 11, 64-bit">
  <img src="https://img.shields.io/badge/install-portable-ff8b17" alt="Portable, no installer">
</p>

<p align="center">
  <a href="#download">Download</a> · <a href="#getting-started">Get started</a> · <a href="#features">Features</a> · <a href="#screenshots">Screenshots</a> · <a href="#updates-and-settings">Updates</a> · <a href="#development">Development</a>
</p>

<p align="center">
  <img src="docs/images/hero.png" width="900" alt="Image Sheet Splitter main window">
</p>

## Features

Image Sheet Splitter is a Windows-first portable utility for sprite sheets, artwork sheets, UI atlases and similar images whose pieces are separated by a solid background color.

<table>
  <tr>
    <td width="33%" valign="top"><h3>✂️ Split</h3>Detects a solid separator background and exports each detected region as its own PNG.</td>
    <td width="33%" valign="top"><h3>🖼️ Many formats</h3>PNG, JPEG/JPG, BMP and WebP sources, one file or a whole folder at a time.</td>
    <td width="33%" valign="top"><h3>🖱️ Drag and drop</h3>Drop files or folders straight from Windows Explorer, or use Add Image(s) and Add Folder.</td>
  </tr>
  <tr>
    <td valign="top"><h3>🏷️ Smart naming</h3>Neutral size-based names, plus descriptive names for Wii U Virtual Console artwork sizes.</td>
    <td valign="top"><h3>🧰 Flexible layout</h3>Detachable Results, draggable splitters, hover help and a built-in Documentation Center.</td>
    <td valign="top"><h3>🔒 Safe updates</h3>Manual-install updater with SHA-256 checks, one rollback copy and health confirmation.</td>
  </tr>
</table>

### Splitting

- **Batch input:** select files or folders, or drag and drop them from Windows Explorer. Folder input scans the selected folder's top level only.
- **Separator detection:** finds a solid separator background and exports each detected region as PNG. Background tolerance and minimum crop sizes are adjustable.
- **Output naming:** generic dimension-based names for normal sheets, with optional descriptive names for closely matched Wii U Virtual Console artwork dimensions. You choose the output directory.

### App and updates

- **Layout:** detachable Results panel, draggable layout splitters, hover help, built-in documentation, configurable logging and configurable settings storage.
- **Stable launch name:** the portable app is always `Image Sheet Splitter.exe`.
- **Version at a glance:** the installed version is shown beside the main-window title for quick verification after an update.
- **Updater:** manual install with cached conditional checks, cryptographic digest verification, rollback and post-restart health confirmation.

## Screenshots

<table>
  <tr>
    <td width="50%" align="center"><b>Sprite sheet on a magenta background split into 8 PNG files</b><br><img src="docs/images/sprite-sheet-output.png" alt="Sprite sheet on a magenta background split into 8 PNG files"></td>
    <td width="50%" align="center"><b>Wii U Virtual Console sizes get descriptive names; other sizes stay generic</b><br><img src="docs/images/vc-artwork-naming.png" alt="Wii U Virtual Console dimensions get descriptive names; other sizes stay generic"></td>
  </tr>
  <tr>
    <td align="center"><b>A folder of JPEG, WebP and BMP sheets dropped onto the window and split</b><br><img src="docs/images/drag-drop-formats.png" alt="A folder of JPEG, WebP and BMP sheets dropped onto the window and split"></td>
    <td align="center"><b>Background tolerance and minimum crop sizes in Settings</b><br><img src="docs/images/settings-detection.png" alt="Background tolerance and minimum crop sizes in Settings"></td>
  </tr>
</table>

<details>
<summary><b>More screenshots</b></summary>

<table>
  <tr>
    <td width="50%" align="center"><b>JPEG sheet on white, split with a higher background tolerance</b><br><img src="docs/images/jpeg-sheet-output.png" alt="JPEG sheet on white, split with a higher background tolerance"></td>
    <td width="50%" align="center"><b>WebP UI atlas on a green background</b><br><img src="docs/images/webp-atlas-output.png" alt="WebP UI atlas on a green background"></td>
  </tr>
  <tr>
    <td align="center"><b>Results panel detached into its own window</b><br><img src="docs/images/detached-results.png" alt="Results panel detached into its own window"></td>
    <td align="center"><b>Hover help on the Split Images button</b><br><img src="docs/images/hover-help.png" alt="Hover help on the Split Images button"></td>
  </tr>
  <tr>
    <td align="center"><b>File logging settings</b><br><img src="docs/images/settings-logging.png" alt="File logging settings"></td>
    <td align="center"><b>Built-in Documentation Center</b><br><img src="docs/images/documentation-center.png" alt="Built-in Documentation Center"></td>
  </tr>
  <tr>
    <td align="center"><b>Manual update check against the stable release feed</b><br><img src="docs/images/update-check.png" alt="Manual update check against the stable release feed"></td>
    <td></td>
  </tr>
</table>
</details>

## Download

<p>
  <a href="https://github.com/TechSavageWorks/Image-Sheet-Splitter/releases/latest"><b>⬇️ Get the latest release</b></a> · <a href="https://github.com/TechSavageWorks/Image-Sheet-Splitter/releases">All releases</a>
</p>

| File | What it is |
| --- | --- |
| `Image_Sheet_Splitter_Windows_x64_Portable.zip` | The portable app: one **Image Sheet Splitter** folder with `Image Sheet Splitter.exe` and a README. |
| `update-manifest.json` | The manifest the built-in updater reads (version, size and SHA-256 of the ZIP). |
| `SHA256SUMS.txt` | SHA-256 hashes for the ZIP and the manifest. |

Extract the folder wherever you want to keep the app and run the EXE. No installation or separate Python runtime is required.

<details>
<summary><b>Note about the v1.7.0 publication run</b></summary>

The v1.7.0 release's ZIP and updater manifest were published with GitHub-provided SHA-256 digests. The original publication workflow reported a failure after uploading the release because its final Unix-style checksum command could not read Windows CRLF line endings; the release itself and tag were created. This is a release-verification scripting issue, not proof of a corrupt application download. The validation script is corrected on main for later releases.
</details>

## Requirements

- Windows 10 or Windows 11, 64-bit.
- No separate Python installation is required for the packaged portable EXE.
- Normal user permissions are enough for regular use. Installing an in-place update needs write access to the folder containing the portable EXE.
- Internet access is optional except for update checks and downloads.

## Getting started

1. Download `Image_Sheet_Splitter_Windows_x64_Portable.zip` from the [latest release](https://github.com/TechSavageWorks/Image-Sheet-Splitter/releases/latest), or build from source as described under [Development](#development).
2. Extract the single **Image Sheet Splitter** folder to where you want to keep the app.
3. Run `Image Sheet Splitter.exe`.
4. Choose an output directory.
5. Add one or more image sheets with **Add Image(s)**, **Add Folder**, or drag and drop.
6. Click **Split Images**.
7. Review the Results panel and the generated per-sheet output folders.

No installer or administrator-only setup is required for normal portable use.

## How to use

- **Select sheets:** use **Add Image(s)**, **Add Folder**, or drag supported files and folders onto the selection area. Folder input scans the selected folder's top level and does not recurse into subfolders.
- **Choose output:** select an output root on the main window. Each input sheet gets its own sanitized output folder. Most crops use neutral names such as `Image_01_640x480.png`.
- **Adjust detection:** start with the defaults. Change **Background tolerance** only if the separator color varies or valid content is being lost. Raise **Minimum width** or **Minimum height** to filter small unwanted regions.
- **Review results:** the Results panel records file additions, detection counts, output files, warnings and errors. It can be resized, hidden, detached and reattached (from the **View** menu) without clearing the current session view.

| Keys | What they do |
| --- | --- |
| F1 | Open the built-in Documentation Center |

<details>
<summary><b>Wii U Virtual Console artwork names</b></summary>

Crops that closely match the known Wii U Virtual Console artwork dimensions use these convenience names:

| Size | File name |
| --- | --- |
| 128x128 | `Icon.png` |
| 854x480 | `Gamepad Image.png` |
| 1280x720 | `TV Image.png` |
| 170x42 | `Logo.png` |

Unrelated dimensions remain generic so the application can be used as a universal image-sheet splitter.
</details>

## Updates and settings

The app checks shortly after startup, every five minutes while it is active, after it returns to the foreground if at least two minutes have passed, and on demand from **Help > Check for Updates**. It never downloads or restarts on its own: the update banner shows the installed and latest versions, short release-note bullets, and explicit **Download** and **Install and restart** actions. Install is blocked while a split is running.

<details>
<summary><b>How updates are checked and verified</b></summary>

The stable updater uses this public GitHub Releases manifest:

https://github.com/TechSavage1989/Image-Sheet-Splitter/releases/latest/download/update-manifest.json

The updater uses conditional requests/ETags and cached results. Network failures do not report the installed build as up to date. Throttling responses are respected with backoff.

Downloaded updates are checked against the expected SHA-256 digest in the release manifest, then validated for safe archive paths, compression limits, expected executable identity and expected version. SHA-256 verifies the downloaded bytes but is not proof of publisher code signing.
</details>

| What | Where |
| --- | --- |
| Settings, logs, cache, downloaded updates, staging | `%LOCALAPPDATA%\ImageSheetSplitter` |
| One rollback backup | `%LOCALAPPDATA%\ImageSheetSplitter\Rollback` |
| Custom settings file | A JSON location you choose in **Settings** |

The first Image Sheet Splitter run can migrate the prior SpriteSheetSplitter configuration and locator when present.

## Troubleshooting

- **No images are detected:** confirm that full separator rows and columns exist and adjust **Background tolerance** gradually.
- **Tiny fragments are exported:** raise **Minimum width** or **Minimum height**.
- **An update check fails:** if the computer is offline or GitHub is unavailable, the app says it could not verify the latest version rather than saying it is current. A throttled check shows when another check can be attempted.
- **An update doesn't come up healthy:** if the new app does not report a healthy visible window, the update helper restores the single retained rollback copy and relaunches the prior executable. Health confirmation must match the update attempt, expected version, executable path and launched process. An existing destination collision is preserved, and staging files are only cleaned after the new app reports healthy and the helper has exited.
- **Old Sprite Sheet Splitter shortcuts:** legacy manually distributed Sprite Sheet Splitter builds had no updater, so the one-time rename to `Image Sheet Splitter.exe` cannot rewrite their shortcuts. Recreate any legacy shortcut once. Later updates keep the running executable's filename, including intentional custom names.

## Development

Read [AGENTS.md](AGENTS.md) and [DEVELOPMENT_HANDOFF.md](DEVELOPMENT_HANDOFF.md) first.

```bash
python scripts/check_root.py
python scripts/check_docs.py
python -m unittest discover -s tests -v
python -m compileall -q src/image_sheet_splitter scripts
```

On Windows, build the portable executable by double-clicking `Build Portable EXE.bat` or running:

```bat
"Build Portable EXE.bat"
```

The build creates `Image Sheet Splitter.exe` and the release assets (portable ZIP, `update-manifest.json`, `SHA256SUMS.txt`) under `release`. Create a clean source archive without relying on `.git` metadata with `python scripts/package_source.py`.

<details>
<summary><b>Source layout and CI</b></summary>

- `src/image_sheet_splitter`: application, runtime paths, updater and version identity.
- `assets/icons`: editable/current icon resources.
- `build/windows`: PyInstaller specification, hook and generated Windows version metadata.
- `scripts`: build support, release/source packaging, version metadata and root hygiene checks.
- `tests`: splitter, updater, path migration and repository-hygiene tests.
- `docs/releases`: versioned release notes.

The Windows build validates the x64 executable, product/version metadata and all 11 compiled icon sizes. Native updater tests exercise replacement and rollback in disposable folders, including paths with spaces, custom executable names, settings and shortcuts. Building needs 64-bit Python 3.10 through 3.15 on Windows and internet access while creating the isolated build environment.

The CI workflow enforces the root allowlist, runs source and native Windows updater tests, builds the Windows executable, tests replacement with that compiled app, and verifies the release package. The manual release workflow repeats native validation before publishing. Check the Actions page for the result on the exact commit being released.
</details>
