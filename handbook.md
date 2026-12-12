# Quick start

Unofficial, unfinished test version for Apple Silicon Macs. Use your own purchased Windows version and your own DLC files. Not affiliated with or endorsed by ATLUS or SEGA. ©ATLUS ©SEGA

Follow these steps once. Leave Terminal open until you see **`Setup finished.`** If you already tried setup, [find your symptom](#if-something-goes-wrong).

## Before you begin

- Download the [test build](https://github.com/nocturne-hd-mac-lab/nocturne-hd-mac/releases/latest) and have [your own Windows installation folder](#obtain-the-windows-files-on-a-mac) ready. It must contain `GameAssembly.dll`.
- Install [Python 3.11 for macOS](https://www.python.org/downloads/macos/) using the **macOS universal2 installer**. First setup needs internet access.
- Allow **36 GB free on the output drive** after installing the Windows files, app and converter. This covers about 13.4 GB for the output and a 22 GB margin. The [18 GB calculation](technical-notes.md#free-space) uses a smaller 4 GB margin that has not been tested under low-space conditions. Allow extra room for downloading and unpacking.
- Back up important saves. Read [what the script checks](technical-notes.md#package-checks) and confirm the source of the package. Apple has not notarized the app.

## Run setup

1. Double-click the downloaded package ZIP to extract it. Keep the extracted folder together.
2. Open **Terminal** (**Applications → Utilities**).
3. Type `sh` followed by **one space**, drag **setup.sh** from the extracted folder into Terminal, then press **Return**. Dragging the file pastes its path.
4. When asked, drag your **Windows installation folder** into Terminal and press **Return**.
5. Setup checks the package files, extracts the app, verifies signatures, and installs any needed Python packages (internet required on first setup).
6. Wait for **“Setup finished.”** Leave Terminal open while setup converts the files. If interrupted, run the same command again. No virtual environment activation is needed.
7. Close Terminal and double-click **OriginalMaterialFree.app** in the extracted folder. If loading seems stuck, check behind the game window for a folder-access prompt.

Keep the converted materials in place. By default, setup puts them in your Library’s Application Support folder and backs up any existing materials setting.

## If something goes wrong

- **`Setup stopped:`** Read the message that follows. Keep the package, partial output and conversion report. Once you’ve addressed the cause, repeat the same command with the same options. If that fails, [send the error message](#logs-and-bug-reports).
- **Loading spinner.** Check for a [folder permission request](#configure-materials-and-open-the-app) behind the app.
- **macOS won’t open the app.** Check that setup finished. Keep system-wide protections enabled. Read [what setup verifies](technical-notes.md#package-checks) or review the [manual steps](#advanced-manual-setup). If the app still won’t open, report the exact message.
- **Not enough free space.** Free extra space before retrying. For a new conversion you can [choose an external drive](#setup-options).
- **Python 3.11 not found:** Install **Python 3.11** using the **macOS universal2 installer** from [python.org](https://www.python.org/downloads/macos/). Close and reopen **Terminal**, then run the setup command again. If you are on an Apple Silicon Mac and see a Rosetta message instead, turn off **“Open using Rosetta”** for Terminal and reopen Terminal.

## Obtain the Windows files on a Mac

The [command-line route was checked on one Mac](technical-notes.md#obtaining-the-windows-files). The Wine and CrossOver route still needs a tester.

- **Command-line downloader:** Set the Windows client's command-line downloader to platform `windows`, direct it to a separate installation folder, and download application **1413480** using your own account. Please ask the organizer for the exact downloader setup if needed.
- **Wine or CrossOver:** Run the Windows client inside Wine or CrossOver, install your own Windows version, and then select that installation folder as your input.

Owned DLC is stored under `dlc/<number>/`.

**Protect your account**

- Enter passwords and verification codes **only** in the official client's prompts, never in commands, reports, or messages.
- Use only your own purchased Windows version and DLC. Never download another person's game files.

## Setup options

You can add extra options to the same setup command if needed. Put double quotes around any path that contains spaces.

- `--output`: Choose a new conversion-output folder, including on an external drive. Check the [space recommendation](#before-you-begin) on that drive.
- `--reuse`: Point to previous converted materials so setup can read from them without changing them. Without this option, setup looks for a previous folder in `materials.json`. The converter reuses files only when its checks pass.
- `--config`: Choose an alternate configuration file for isolated checks.

Example:

```sh
sh setup.sh "/absolute/path/to/windows-install" \
  --output "/absolute/path/to/converted-game-materials" \
  --reuse "/absolute/path/to/previous-converted-game-materials"
```

Keep these rules in mind when using options:
- Run the command from the extracted package folder, or use the dragged `setup.sh` path as in Quick start.
- Keep the output and any alternate configuration file outside the Windows files, the package folder, previous materials, and saves.
- Run only one conversion at a time.
- Repeat the same command to resume an interrupted conversion, and keep `.conversion-cache/` (setup’s saved progress folder) with its output.

## Configure materials and open the app

- **Configuration file:** After conversion succeeds, setup writes `~/Library/Application Support/org.smt3hd.restoration/materials.json` by default so the app knows where your converted materials are.
- **Usability check:** Setup reports whether the materials are usable. Any `unsupported`, `refused`, or `rejected` files prevent setup from finishing. Missing optional DLC is reported separately. If setup stops, please keep the report and ask the organizer for help.
- **Folder permissions:** First-launch permission prompts can hide behind the game window, including prompts for external drives. If access was denied, check **System Settings → Privacy & Security → Files & Folders** for the app, allow access if the app is listed, and reopen it.
- **App folder:** Keep the app’s contents together. Do not copy converted materials into it.
- **Saves:** Normal saves are in `~/Library/Application Support/org.smt3hd.restoration/original/player/`. Please keep your existing saves; setup does not replace them.

## Choose a language

The app uses your Mac’s first preferred language if it is supported, and otherwise uses English.

Available languages: Japanese, English, French, Italian, German, Spanish, Traditional Chinese, and Korean.

To play in another language for one launch, pass `--original-language` with `japanese`, `english`, `french`, `italian`, `german`, `spanish`, `tchinese`, or `koreana`:

```sh
open -n "/absolute/path/to/OriginalMaterialFree.app" --args --original-language english
```

**Entering names:** Select names from the on-screen character table. Direct typing and the OS input method are not connected to the name field.

## Advanced: manual setup

If `setup.sh` finished, you can skip this section.

<details>
<summary>Run the setup steps manually from the extracted package</summary>

1. From the extracted package folder, check the package checksums (`SHA256SUMS`), unpack `app.zip`, create a Python virtual environment (`.venv`, a self-contained folder for the converter’s packages), install its packages, and verify signatures:

```sh
shasum -a 256 -c SHA256SUMS
unzip app.zip
cd converter/work/restoration/tools/material-converter
python3.11 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
codesign --verify --strict media-tools/macos-arm64/ffmpeg
codesign --verify --strict media-tools/macos-arm64/ffprobe
codesign --verify --deep --strict ../../../../../OriginalMaterialFree.app
```

No virtual environment activation is needed: the commands below call `.venv/bin/python` directly.

2. After all checks above pass, remove the quarantine attribute (`com.apple.quarantine`, macOS’s downloaded-file mark) **only** from the included app and media tools:

```sh
xattr -dr com.apple.quarantine ../../../../../OriginalMaterialFree.app
xattr -d com.apple.quarantine media-tools/macos-arm64/ffmpeg media-tools/macos-arm64/ffprobe
```

An absent attribute needs no action. Do not disable system-wide checks.

3. Choose a new output folder for the converted game materials, separate from the input folder and the app, and run the converter. For example:

```sh
.venv/bin/python -B convert.py "/absolute/path/to/windows-install" \
  "$HOME/Library/Application Support/org.smt3hd.restoration/converted-game-materials" \
  --kind all --keep-free-gb 22 \
  --shader-supply "../../../../../OriginalMaterialFree.app/Contents/Resources/Data/StreamingAssets/MacShaderSupply"
```

4. Check the top-level `counts` in the output folder’s `conversion-report.json`:
   - `converted`: generated files
   - `retained_in_app`: supplied tables
   - `not_owned`: absent optional DLC
   - Do not use outputs with `unsupported`, `refused`, or `rejected` files, a failed command, or any `conversion-failure.json`.
   - If an error occurs, keep the partial output and repeat the same command with `--resume` after resolving the error.
   - For an update, choose a new output folder and add `--reuse "/absolute/path/to/previous-converted-game-materials"`. The old folder is read only. An interrupted update can use both `--resume` and `--reuse`.

5. Back up any existing `materials.json`, then write it with your absolute conversion-output path:

```json
{"root":"/absolute/path/to/converted-game-materials"}
```

Place it at `~/Library/Application Support/org.smt3hd.restoration/materials.json`, then double-click **OriginalMaterialFree.app**. The converter does not write this configuration for you.

</details>

## Logs and bug reports

Read [known issues](known-issues.md). Include your Mac chip, macOS version, the identifiers from `version.json`, what you did and how the result differed from what you expected. Label spoilers for mid-game, late-game and ending details or screenshots.

- **Conversion report** — `conversion-report.json` in the conversion output folder.
- **App log** — look for `~/Library/Logs/SMT3HDRestoration/Nocturne HD/Player.log`. This is the [expected location](technical-notes.md#logs). Logging in the final archive is unconfirmed.

**Before sharing anything**

1. Copy the file first.
2. Replace your home path, account, and full name with `REDACTED`.
3. Check the copy for any remaining names, email addresses, personal folders, private URLs, and credentials.

Send only relevant error lines via [GitHub Issues or the tester Discord](README.md#how-to-report-bugs--join-discord). If you’re unsure, describe the symptom without an attachment. Never send Windows files, converted materials or saves.
