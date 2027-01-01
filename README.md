# CowNotes

An iOS Notes-style app for Android (plus the web/PWA version) that stays completely offline on your device. No accounts, no cloud tracking, and all your notes can be backed up into one `.db` file whenever you want.

## What's in it

- **iOS Notes look & feel** — clean folders, pinned notes, recently deleted bin, dark/light mode, and smooth transitions.
- **Offline first** — everything (notes, images, drawings, audio memos) stays stored locally on your device.
- **Easy `.db` backup & restore** — export your whole database via Android's share sheet (Google Drive, WhatsApp, Telegram, or local storage) and import it back with merge or replace options.
- **Checklists & folders** — interactive checkboxes with strike-throughs, custom folders, Pinned Notes, and Recently Deleted.
- **Voice memos & dictation** — inline audio recording with animated waveform bars and speech dictation.
- **Drawing canvas** — freehand sketching with color swatches, undo, and note embedding.
- **Inline math** — write something like `25 * 4 =` inside a note and it solves it automatically.
- **4-digit PIN lock** — lock private notes behind a passcode.

## Repo layout

- `android-app/` — Kotlin + WebView Android app (includes `build-apk.bat` and Gradle wrapper)
- `public/` — Core web/PWA files (`index.html`, `css/`, `js/`, `icons/`, `sw.js`, `manifest.json`, plus a prebuilt `CowNotes.apk`)

## Running / Building

### Android APK
If you just want to try it on Android, you can download `CowNotes.apk` from the [Releases](https://github.com/Krrixhnaa/CowNotes/releases/latest) page (or grab [`public/CowNotes.apk`](public/CowNotes.apk) in the repo).

To build the APK yourself:

```bash
cd android-app
./gradlew assembleDebug
```

*(On Windows, you can also run `build-apk.bat` inside `android-app/`.)* The output APK will be at `android-app/app/build/outputs/apk/debug/app-debug.apk`.

### Web Version
Serve the `public/` folder with any static HTTP server, for example:

```bash
cd public
python -m http.server 3000
```

Then open `http://localhost:3000` in your browser.

## License

MIT — feel free to use, tweak, and build on it.