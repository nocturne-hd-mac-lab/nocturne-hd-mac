# Known issues and tested scope

Unofficial, unfinished test version. Not affiliated with or endorsed by ATLUS or SEGA. ©ATLUS ©SEGA

**Help test the current build.** Try entering a name, playing through a battle or leaving a controller idle. If something goes wrong, [report the symptom](README.md#how-to-report-bugs--join-discord) with the identifiers from `version.json`. Keep your original saves and [remove personal details from logs](handbook.md#logs-and-bug-reports). Label spoilers.

## What has someone actually played?

| Build | What we saw | What remains open |
|---|---|---|
| App and converted files in the [test record](technical-notes.md#startup-checks-by-build) | Japanese and English reached title processing in silent background runs without input or loading errors. | Visible title screen, actual play, in-game movie appearance and sound, normal exit. |
| Earlier eight-language app | All eight languages reached title processing in background runs. | Gameplay and long text in each language. |
| Earlier Japanese/English app, with the original nine-donor material root | The developer played through the first battle in Japanese. The log showed no exceptions. One ⌘Q exit followed normal shutdown with no crash report. | Later progression, DLC screens and save migration. |

The [first outside tester](README.md#current-status--what-needs-testing) reported problems on another Mac. The measurements above cover the developer’s Mac. We still need reports from new installations and from people playing the updated build.

## Tests that would help

- **Controller input.** With a physical Xbox controller, check for repeated down input while idle. Try USB and Bluetooth. Check button prompts on recognized Xbox, PlayStation and Switch controllers. The fix passed focused code tests. Hardware results are still needed.
- **Display.** The developer checked fullscreen resolution changes on one Mac. Try changing displays while running or reopening the app on a second display.
- **Names and languages.** Use the [on-screen character table](handbook.md#choose-a-language). Direct typing and the OS input method are unavailable. The Traditional Chinese fix passed [code tests](technical-notes.md#name-entry). Inspection found no equivalent stopping stub in the other seven languages. Some Traditional Chinese and Korean characters are missing in the original fonts. Please test name entry in play.
- **Installation.** We still need checks of browser downloads, setup on a clean Mac, other hardware encoders, 8 GB and 16 GB Macs and external drives. Minimum system requirements are unconfirmed.

## If setup or loading stops

- [Check folder permissions](handbook.md#configure-materials-and-open-the-app). A newly signed app may request access again. A missing or unreadable materials folder should show an error and a Quit button. Background verification logs the error and exits. Code tests cover this behavior. The packaged dialog and external-drive permission flow need a human check.
- [Resume in place or reuse a previous conversion](handbook.md#setup-options). Keep `.conversion-cache/` with its output. Damaged files, changed procedures, videos from another Mac and older files without compatible checkpoints may need conversion again. Diagnostic commands for a single route require empty output folders.
- [Check disk space](technical-notes.md#free-space). A resume was refused when there was too little space. The default 4 GB floor has no low-space trial.
- [Report an app or media tool that won’t open](handbook.md#if-something-goes-wrong). A local ZIP test initially blocked both media tools. Both started after the package-specific steps. Browser downloads may behave differently. Keep system-wide protections on.

## What conversion checks cover

The converter uses the supplied layouts and original values. It preserves image formats, animation curves and BC6H cubemaps. Use Python 3.11 and the pinned converter requirements. Keep `scene-template-supply/` beside `convert.py`. Changed suppliers and unsupported original scene versions stop conversion. No Unity Editor or external scene tool is required.

See [conversion time](technical-notes.md#conversion-time), [shader memory and worker limits](technical-notes.md#shader-workers) and [video checks and bundled tools](technical-notes.md#video-and-media-tools). A conversion that passes these checks can still have problems during play.
