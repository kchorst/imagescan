# Images4TimeLine

A Windows 11 app that scans a USB drive and the laptop's own drive, then finds photos that look like one or more example photos (portraits, cats, a plate of food, churches, bridges, towers), and lets you refine the results with More like this / Fewer like this. Everything runs offline on a CPU-only laptop. The app never changes or renames a photo and writes nothing to the scanned drive. The one thing it can remove is a duplicate folder, when you ask for it: after checking every file and asking you, it moves the folder to the Windows Recycle Bin, never deleting permanently.

## Status

Milestones M0 to M5 of the design specification (Spec v0.2, kept as a Google Doc) are built: the matching check, the drive-safe scanner and index, the similarity engine, the interface, export, and the packaging and verification tools. Current version: 0.4.1. A [user guide](USERGUIDE.md) walks through each task. Real use on a 1 TB USB drive has driven the fixes so far. The main flow (setup, launch, scan, search, export, delete to the Recycle Bin) has passed on Windows. Still to check there: dump counts, hiding results, the blocked delete after a failed comparison, the ONNX export, the packaged .exe and hardware acceleration.

## What is in this folder

| Path | What it is |
|---|---|
| `USERGUIDE.md` | Task-by-task walkthrough |
| `setup.bat` | Installs what the app needs, once |
| `launch.bat` | Starts the app |
| `Images4TimeLine.pyw` | The launcher without a console window (`launch.bat` starts it) |
| `app_main.py` | Entry point of the packaged app |
| `imgscan/` | The application: `scanner.py` (drive-safe scanning), `service.py` (all behaviour), `server.py` and `ui/` (the interface), `search.py`, `embed.py`, `export.py`, `dupes.py` (duplicate folders), `maintenance.py` (backups, restore, recovery) |
| `export_model.py` | Exports the CLIP model to ONNX once, so the app no longer needs torch |
| `packaging/` | `build.bat` and the PyInstaller spec that build `Images4TimeLine.exe` |
| `tools/verify.py` | Memory, no-writes and restore checks |
| `tests/` | The automated tests |
| `requirements*.txt` | Dependencies: app, window, development, build |
| `LICENSE`, `THIRD_PARTY_NOTICES.md` | The license, and the licenses of what the app uses |

## Run it (Windows)

1. Unzip the folder. Install Python 3.10 or later from python.org if you do not have it.
2. Double-click **`setup.bat`** once. It shows three steps: components, matching engine, model download.
3. Double-click **`launch.bat`**. A "Starting" window shows until the app window opens. If something stops the app from starting, a message box says why.

If the window does not open, run `python -m imgscan gui --browser` in this folder, which opens the same app in your browser.

### What you will see

1. **First run (three steps):** choose the source drives (press **Refresh drives** if the USB drive was plugged in late), tick the folders to scan (nothing is ticked at first; ticking a folder includes its subfolders; untick any of them; folders that Explorer shows under another name are labelled, for example "Photos (Explorer shows: Pictures)"), choose the export folder (the picker has a **New folder here** button; it must not be on the USB drive).
2. **Scanning:** the **Scan** button opens the scan panel, where **Start scan** begins and **Choose folders** changes what is ticked. A scan adds new and changed photos, removes ones that are gone, skips photos already scanned and remakes missing thumbnails. One block then shows everything: the state with its button (**Stop scan**) beside it, the stages (load model, find photos, match photos, save), a progress bar, counts, time left and the current folder. It fills the screen while searching is closed and becomes a bar above the results otherwise. **Scan details** opens the full panel. A session ends by itself after 30 minutes, and after a short break (5 minutes by default) the next one starts. **Stop** takes effect at once; **Resume scan** carries on, and everything scanned so far is kept. Unplugging pauses the scan until the same drive is back. On battery below 20% it pauses until you connect the charger (change this in Settings).
3. **Search:** press **Choose photos**, or **Drag and drop** to open a drop area, then **Start search**. With two or more example photos the results match their average, so use photos of the same subject. A photo does not have to be in the index. **Clear search** empties the contact sheet, the example photos and the selection; saved searches and their marks are kept.
4. **Contact sheet:** tiles are ranked best first, each with a score and its source (Laptop or USB drive). The **similarity slider** only changes where the list is cut, with a live count (Looser shows more, Stricter fewer). The **zoom slider** changes tile size.
5. **Select tiles:** click a tile (the picture too) to select it. Ctrl+click adds or removes one, Shift+click selects a run, and the **Select** box toggles one. **Select...** offers none, invert, the strongest N, and scores at or above a value. With a selection, a bar offers **Export**, **Change folder**, **Open folder**, **More like these**, **Fewer like these**, **Dismiss** and **Clear selection**.
6. **Refine:** mark tiles **More like this**, **Fewer like this** or **Dismiss**. Each mark takes effect at once. **Undo last** reverses the latest one and **Clear all** removes them all. Marks belong to one saved search.
7. **Press the arrow button on a tile** (or double-click it) to enlarge it beside the seed. Arrows step through results; the buttons stay visible at the bottom: More, Fewer, Dismiss, Select, Export, Change folder (with the current folder shown), Open folder, Add to seeds (blends this photo with the current seeds and keeps your marks and notes), Replace seeds (starts a new search from this photo alone; the old one stays in Saved searches), Show in File Explorer (opens the folder with the file highlighted) and Open original (your default viewer).
8. **Keyboard:** arrow keys move (Shift+arrows extend the selection), **Ctrl+A** selects all shown, **M** More, **F** Fewer, **X** Dismiss (for the whole selection when several tiles are selected), **Space** toggles the focused tile, **Enter** opens the compare view, **Esc** clears the selection or closes a dialog. There is no Delete key.
9. **Notes and utilities** on each tile: a note box, Copy File Path, Share Image (Clip) (copies the picture to the Windows clipboard).
10. **Export:** select tiles and press **Export**, here or in the compare view. The current export folder is shown beside the button; **Change folder** picks another and **Open folder** shows it in File Explorer. HEIC becomes JPEG with its details kept; JPEG is copied unchanged; the file date is set to the date taken; names start with the date and time taken (`2023-09-14_142208_IMG_8912.jpg`, switchable); each photo gets a text file beside it with its source path, capture date, similarity score, query context and your note. Exact copies are exported once, and the app says how many were skipped. Location can be removed in Settings.
11. **Coming back later:** press **Saved searches**; each one reopens with their seeds, marks, notes and sliders. With the USB drive unplugged, searching and viewing still work; only export, copy image and open original need the drive. On opening, the top bar can show how many new photos there are; the app never scans on its own.
12. **Duplicate folders (Duplicates button, top bar):** lists folders whose photos all exist, with the same names and sizes, in another folder, for example a camera folder `100CANON` copied and renamed `Rome 2019`. Each row shows the two folders side by side (by default only pairs where one has a camera-style name such as 100CANON, DCIM or IMG_1234; the patterns can be edited in Settings). The app suggests keeping the folder that is not camera-named, but **you choose** with **Keep this folder**; the cards are labelled **KEEP** and **DELETE** and say how many photos are only in that folder. **Delete folder...** lists every file of both folders, videos and other types too. Anything only in the folder to be deleted, a folder inside the other, a link or an unreadable part means **Do NOT delete**, with the files named. If the check passes, the app asks you to confirm; **Compare contents first** reads both folders and compares the actual bytes; if any file differs, the app remembers it and will not delete until a later comparison passes. The folder then goes to the **Recycle Bin**. Where there is no usable Recycle Bin (many removable drives, a bin that is switched off or too small), the app does not delete and you use **Show in File Explorer** instead.

    **Dumps:** a folder whose name has a word ending in "dump" or "dumps" ("Camera Dump", "PhoneDump", not "Dumplings"; the word can be changed in Settings), with everything under it, is shown under **Dumps**: how many of its photos also exist elsewhere and how many are only there. Copies are compared by content, so renamed copies count and resized or edited ones do not. The first count reads the files and shows its progress; what was read is remembered. Copies seen only on an unplugged drive are counted separately, not as "also elsewhere". Videos and other files are not counted. The app never deletes in a dump: **Show in File Explorer** opens it.

    **Hide** keeps a result out of the list, through Refresh, restarts and scans, until a scan finds photos added, removed or changed in its folders. **Show hidden** brings them back.

13. **Settings (gear):** sources and folders, Scan, export folder, camera-style folder patterns, file-name date/time, remove location, scan speed (Gentle, Faster, Auto), session length, automatic continue and break length, battery level, rest timings per drive, Back up now, Restore, the skipped-files list (with Show in File Explorer), clear thumbnails, clear index, delete saved searches.

Everything is stored in `%LOCALAPPDATA%\VisualImageScanner` (index, vectors, thumbnails, saved searches, logs, backups).

## Command line (still available)

`python -m imgscan scan "D:\Photos" --usb`, `search --seed <photo> --open`, `status`, `calibrate`, `skipped`, `backup <folder>`, `restore <backup>`, `cleanup`, `selftest`.

## Build the Windows app (M5)

    packaging\build.bat          # creates .venv, exports the ONNX model if needed, runs PyInstaller
    python tools\verify.py --photos "D:\SomeFolder"

The result is `dist\Images4TimeLine\Images4TimeLine.exe` (no console window, WebView2 ships with Windows 11). `export_model.py` makes the ONNX model once so the app no longer needs torch. It compares the exported model with torch on 48 of your own photos (scan first, or name a folder) and the app uses the export only if it passes. `tools\verify.py` checks memory while scanning (under 1.2 GB) and while reviewing (under 500 MB), that nothing is written to the scanned folder, and that a backup restores correctly.

## Tests (no model download, no photos needed)

    pip install -r requirements.txt -r requirements-dev.txt
    python -m unittest discover -s tests -t .   # about 3 to 4 minutes; test_m2 needs: pip install onnx

`tests.test_ui` runs the real page in jsdom (needs node and `npm install jsdom`; set `JSDOM_DIR` to the folder holding `node_modules`). It is skipped if node is missing.

## What is checked and what is not

Checked here (Linux, generated photos, stand-in model): scanning, extra photo types and the report of ignored types, unreadable and link folders, Explorer display names, create folder, sessions, crash recovery, unplug and resume (simulated), the search maths and feedback, saved searches, notes, dropped-in seeds, every export rule (HEIC to JPEG, GPS removal, naming, date, text file, exact copies, collisions), settings, backup and restore, the web server (token, host check, routes), and the whole page driven end to end in jsdom: wizard, scan, search, feedback, sliders, export, compare view, keyboard, settings.

Not checked, because it needs your Windows machine: the window itself (pywebview), dragging files from Explorer onto it, Show in File Explorer, the ONNX export, drive letters and volume serials, OneDrive placeholders, the Windows clipboard copy, Open original, HEIC files from your phone, the PyInstaller build, real memory numbers, and how good the matches look on your photos.

## Photo types

Photos: JPG, JPEG, JFIF, JPE, HEIC, HEIF, PNG, WebP, TIFF, GIF (first frame), BMP. Videos (MOV, MP4 and others) are counted and skipped. Other file types, such as camera RAW, are ignored and listed in the scan panel.

## Known limits

- A file that takes more than 30 seconds to read or decode is skipped after it finishes; Python cannot cut a stuck read off.
- After a restore, or after clearing the thumbnail cache, thumbnails are missing until the next scan makes them again (it reads the originals once more; the stored vectors are kept). Backups do not include thumbnails.
- Changing the model needs a full re-index (Settings, Clear index).
- Portrait matching finds similar-looking portraits, not the same person; More/Fewer feedback helps.

## Design

The design is the Google Doc "Windows 11 Visual Similarity Image Scanner: Spec v0.2".

## The matching model

`setup.bat` downloads OpenAI's CLIP model (`openai/clip-vit-base-patch32`) from Hugging Face. The model is not part of this repository and the license below does not cover it. OpenAI's [model card](https://huggingface.co/openai/clip-vit-base-patch32) calls it a research output, says any deployed use, commercial or not, is out of scope, and rules out surveillance and facial recognition. Read it and decide whether your use is acceptable.

This app is for matching photos by how they look. It is not facial recognition and does not identify people.

## License

[PolyForm Noncommercial 1.0.0](LICENSE): free to use, change and share for noncommercial purposes. It is source-available, not open source. Other components keep their own licenses: see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
