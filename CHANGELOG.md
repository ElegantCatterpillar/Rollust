# Changelog

All notable changes to Rollust are listed here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/).

Write each entry as something the user notices, in one short sentence. Add the same entry, in Spanish, to `CHANGELOG.es.md`: the app shows the notes in its own language.

## [Unreleased]

## [1.3.4] - 2026-12-17

### Fixed

- A folder you tick outside the date range stays ticked once Rollust finishes reading it.

## [1.3.3] - 2026-12-12

### Changed

- Rollust uses much less of your PC while it waits or sits in the background, and its animations pause when you are not looking at the window.
- Copies that skip many photos already on your PC, and starting a copy, no longer make the window stutter.

### Fixed

- If Rollust closes in the middle of a copy, it remembers the photos it already copied instead of forgetting them.

## [1.3.2] - 2026-12-12

### Changed

- When you update from an older version, the update card in Settings lists the changes of every version you missed, newest first, instead of only the latest one.

## [1.3.1] - 2026-12-11

### Changed

- Explore now starts with your oldest month selected, and reads and copies from the oldest photos to the newest, so the ones you would miss most are saved first.

## [1.3.0] - 2026-12-10

### Changed

- Explore lists the iPhone's folders first and reads only the folders you pick, so it opens in seconds instead of reading the whole iPhone.
- An unread folder shows its file count and an estimated size ("~"); the real size shows once it is read.
- Source estimates what is new from the folders since your last copy: "~1,240 files · ~114 GB in folders since your last copy".

### Fixed

- Coming back to Explore during a copy or a delete no longer cancels it by reading the iPhone at the same time.

## [1.2.4] - 2026-12-10

### Fixed

- The installer and the uninstaller show the Rollust icon instead of the generic one.
- "View update" in the new-version notice opens Settings → Updates, where the update downloads, instead of only saying where to go.

## [1.2.3] - 2026-12-09

### Fixed

- The notes of an update and the "See all changes" link show in the app's language.

## [1.2.2] - 2026-12-09

### Fixed

- Opening Rollust always checks for a new version, even if it already checked earlier that day.

## [1.2.1] - 2026-12-09

### Fixed

- When the iPhone shows nothing from the last 30 days, a notice now says recent photos may be missing and that restarting the iPhone brings them back.

## [1.2.0] - 2026-12-09

### Added

- Delete from the iPhone lets you choose a date range with the same bar as Explore (All, Older than a year, Last 12 months, This year, or your own months or days). Only the files taken in that range are deleted; the rest stay on the iPhone.
- When edited photos or videos stay on the iPhone, the delete step says so in a notice you can't miss, with how many there are and that you delete them yourself in the Photos app. "Why?" opens the explanation in Help.

### Changed

- In Backup history, the files that left the iPhone show as a summary (how many are on the PC and how many are not), and the list opens when you ask for it. The title and that summary stay put; only the activity scrolls.
- Under the date range, the delete step lists only the reasons files stay that apply, instead of every reason with a zero.

## [1.1.0] - 2026-12-08

### Added

- After deleting from the iPhone, the result shows what stayed on it, folder by folder, with the date each file was taken, why it stayed and what to do: delete it yourself in Photos (and open the PC copy to see which one it is) or make another copy first.
- Help has a new "Common problems" section: what to do when an edited photo is still listed or an edited photo or video stays on the iPhone, why Rollust counts more files than Photos, what comes back after reconnecting, and why it stops when the screen locks. The end of a delete links to it.
- When a copy finishes, fails, waits for the iPhone or runs out of disk space, when files are deleted from the iPhone, and when an update is available, Notices says so with a Windows notification and sound, even when that iPhone's copy runs in the background.
- Notices warns when Explore cannot read an iPhone, and when an iPhone shows far less than the space it uses and its newest photo is months old, so a backup does not silently miss the newest photos. Both warnings go away once the read works and shows everything.

### Changed

- Edited videos, like edited photos without an edit file, stay on the iPhone after a delete, and the delete summary says to delete them in Photos: deleting them from the PC only removes the edit.
- Rollust always opens on Source. Prepare is no longer a step: the new Guide button, between Notices and Help, opens it as a window, and it opens by itself the first time.
- Each iPhone keeps its own tab, step and progress. Back and the step dots stay on that iPhone, and a step with nothing to show yet is locked instead of opening empty.
- While an iPhone copies or deletes, its Explore and Destination screens are view-only. After a copy you can prepare a new one; the last result stays open until the new copy starts.
- The guide no longer blocks when the Apple driver is missing: it says so and lets you go on.
- Settings → Appearance, Data and privacy, License and Uninstall fit without scrolling. In Appearance the custom accent color opens in a small window under its swatch and the preview is one line; Data and License show their items in two columns.
- Backing up again is much faster: copies that Rollust already checked and that have not changed on the PC are not read again. Deleting from the iPhone still checks every file again first.
- Reading the list of files on the iPhone again is faster: Rollust asks for them in groups instead of one at a time. The first read after plugging it in takes as long as before.
- When the iPhone is unplugged or locked, its tab says "Disconnected" and Explore and Destination wait for it instead of failing when the copy starts. They unlock by themselves when it is back, and your selection is kept.
- The Result screen has two buttons instead of "New backup": "Back up another iPhone" goes to Source, and "Back up this iPhone again" goes to its files and waits while that iPhone is not connected.
- The log no longer fills up while the Source screen waits: the device list is written only when it changes, and it is checked less often once the iPhone is ready.
- On Source, an iPhone's state ("Ready", "Locked", copying) is shown as a chip, and "Backup history" sits below it at the same width.

### Fixed

- Files you delete from the iPhone no longer show up again in Explore until you unplug it. The iPhone keeps listing them until then; if one was not really deleted, it shows again after reconnecting.
- When the iPhone stops answering during a delete, the delete stops right away instead of failing file by file. A window tells you where it stopped, how many files are left on the iPhone, and how to get it back (unlock it, plug it in again or restart it), and Delete again checks what is left.
- That window also shows when the iPhone stops letting Rollust read its files, or says a file was deleted while it is still there. Before, the delete went on to the next files and then stopped with a plain error.
- Source tells an iPhone that stopped answering ("Not answering", with a red notice to plug it in again or restart it) apart from one that is only locked. Before, both said "Locked".
- Source no longer scrolls at 1024x700 while it waits for an iPhone and shows the cable tip.
- Deleting an edited photo now actually removes it. Before, Rollust reported its files deleted, but the iPhone brought them back. Now the photo goes through its edit file (IMG_O####.AAE), so the original, the edited copy and the edits leave together. The iPhone list drops the photo only after you reconnect it, and the end of the delete says so. An edited photo without that file can't be deleted from the PC: it stays whole, and Rollust tells you to delete it in Photos. If any file of a photo can't be deleted, the whole photo stays.
- With Windows "Text size" above 100%, the window grows by the same amount, so screens keep their layout instead of scrolling. It never grows past the screen and never shrinks a window you enlarged.
- A date range you chose in Explore is kept when the iPhone shows more folders after reconnecting: folders outside the range are no longer picked.
- ProRAW photos (.DNG) and TIFF files are recognized and checked instead of showing "Unrecognized format"; a cut-off copy fails verification.
- WebP and JPEG XL images and camera RAW photos (CR2, NEF, ARW, PEF, SRW, ORF, RW2, RAF) are recognized and checked too, instead of showing "Unrecognized format".
- During an automatic update the installer window shows its full installing page. It used to paint only one corner and leave the rest gray.

## [1.0.0] - 2026-12-01

### Changed

- Rollust is now freeware under the Rollust Freeware License: still free for personal and commercial use, but its source code is no longer published. Settings → License lists the bundled third-party licenses.
- Deleting from the iPhone is its own step in the wizard, after Copy. It is always shown, grayed out when the job does not delete.
- Before deleting, Rollust always reads again from the iPhone the files that were already on the PC and compares their SHA-256 with the copy. A file that does not match stays on the iPhone.
- The Windows title bar follows the app theme: light or dark everywhere, and on Windows 11 the same colors as the app.
- The window can't be made smaller than the size it opens at (1100×720), unless the screen is smaller.
- Every screen and the Settings, Help and report dialogs use the extra room when the window is maximized.

### Added

- Back up several iPhones at once, for example on two USB ports. Each iPhone gets its own folder inside the destination and its own card above the copy, where you pause, cancel, retry or see the result of that iPhone. The tray lists every iPhone and can pause or resume them all, and the next copy of an iPhone goes back to the folder it used before.
- Explore shows how many backed-up files were deleted from the iPhone since, and "View history" lists them with whether the PC copy is still there, plus each iPhone's recent activity. Clean only forgets them in Rollust; it never touches the iPhone or the PC.
- Rollust remembers each iPhone and what was backed up from it and where, in a file encrypted with Windows so only Rollust on your account can read it. Explore marks files backed up and still on the PC in green, and files backed up but no longer at that path in yellow ("No longer there"), with the date and folder; it never searches other folders. Settings → Data can forget it.
- Uninstalling now honors the two boxes in Settings → Uninstall: it deletes your settings, or the scan cache, the iPhone history and the logs, only if you checked them. Your copied photos and their reports are never touched.
- While it deletes, the Delete screen shows two bars (re-verified and deleted), the file in hand, how many were deleted, stay or failed, and a live log. When it ends it says how much space was freed and lists the files that stayed on the iPhone with the reason.
- A photo's edit file (.AAE) rides on its photo's row in Explore and follows it: it is copied with it and stays on the iPhone while its photo stays.
- Source lists the iPhones Rollust already knows and counts in the background what is new on each.
- Each iPhone's tab in the title bar closes from its X.
- The device history marks cancelled copies.
- Explore shows a progress bar and a percentage while it checks the iPhone for changes. Each folder weighs its file count.
- A custom installer with Rollust's own pages. The installer and the uninstaller speak Spanish when Windows is in Spanish.

### Fixed

- Explore reads the iPhone again after a delete, so it lists only what is left.
- An iPhone set up again after its copy shows one tab instead of two.
- Opening another iPhone's copy from the title bar no longer hides the tab of the iPhone you were setting up, and its Explore refresh keeps running.
- After "New backup", the last copy's Copy / Delete and Result screens stay open until the new copy starts, so you can still go back and delete from the iPhone what was verified. They no longer open empty.
- Coming back to Explore (e.g. from Destination) shows the green "already on the PC" marks right away instead of turning everything blue until the check of the iPhone ends.
- The Copy and Result steps stay locked for an iPhone being set up that has no copy yet.
- After a cancel, Rollust stops verifying the files that were already in the destination.
- Prepare finds the iPhone on its summary without pressing Check again.
- The Copy, Delete and Result screens no longer scroll as a whole page; the lists inside them scroll instead.

## [0.2.0] - 2026-11-24

### Added

- Rollust looks for new versions when it opens and once a day (you can turn it off in Settings → Updates). It only tells you; it downloads and installs a signed update when you click "Download and install", and never during a copy.
- The Source screen keeps looking while iPhones are listed, so you can plug in another one. While waiting it speaks about your iPhone and only mentions that you can connect more than one.
- Closing the window sends Rollust to the tray, and the scan and the copy keep going. The tray icon and the taskbar button show how the copy is going, and choosing Exit during a copy asks first.
- "Delete from iPhone…" on the Result screen shows what it would delete (only files copied and verified), asks you to tick a box and type a word, and checks each file on the PC again before deleting it. It worked on a real iPhone; it stays turned off in builds until you decide to turn it on.
- "Report a problem" on the Result screen opens a GitHub issue already filled in with what happened, the copy and the log, without your Windows user, folders, iPhone name or serial numbers.
- If the iPhone stops answering mid-copy (unplugged or locked), the copy waits for it, reconnects by itself and goes on from the same file.
- Copies photos and videos from an iPhone connected by USB to a folder on the PC.
- The Source screen shows the iPhone model (e.g. "iPhone 15 Pro Max") and the name you gave it.
- Rollust starts Apple's device service by itself when it is off; if it can't, Source and Prepare explain why the model is missing, open Apple Devices, or report the problem on GitHub.
- The steps in the title bar go back to any step you already reached and use the guide colors: green done, blue current, amber with a skipped item, gray not reached.
- The Explore screen lists the iPhone's folders and files so you can pick exactly what to copy, with search and a running total of files and size.
- The Explore screen has a date range: presets (Everything, Over a year old, Last 12 months, This year) with tooltips that explain each one and preview its dates, files and size, From/To dates and a draggable slider over a per-month histogram (hover a month to see its files and size) mark the files to copy, showing what stays out and files with no date.
- The date range moves by whole months by default (month pickers, arrows: 1 month, Shift+arrows: 1 year); the "Pick days" switch turns on day precision, and the choice is remembered.
- The Destination screen picks the folder (with an optional root folder, "Rollust" by default), checks the free space, and remembers the copy options: mode, integrity check on/off, skip existing, deep check, verifier threads, sounds and auto reconnect.
- The Destination screen fits the window without scrolling; skip existing, deep check and verifier threads live in an "Advanced options" window that warns before you change them and only applies them when you confirm.
- Language and theme are picked with compact ES/EN and System/Light/Dark toggles in the title bar.
- The Copy screen shows real progress (files and size copied, speed, time left, files verified, the current file and the last ones checked), pauses and resumes between files, cancels, and alerts with sound and a notification when the iPhone disconnects or locks, the drive fills up, or the copy ends.
- Verifies every copied file (size, hash and decoding) in parallel while the copy continues.
- Report per folder that says which iPhone folders are safe to delete.
- Source screen: pick the connected iPhone (shows iOS version and space used, warns when it is locked); other connected drives show only as a small line, not as rows. While no iPhone is found it waits, detects it by itself and lists the steps, including installing Apple Devices for the USB driver.
- Skips files that were already copied, so an interrupted copy resumes where it stopped.
- Logs in `%LOCALAPPDATA%\Rollust\logs` (last 7 days) to help report problems.
- Desktop app with light and dark themes, in English and Spanish.
- Step-by-step "Prepare iPhone" guide: one setting per view with an illustration of the iPhone screen, skip or go back at any step, a summary at the end and a new photo check. It remembers where you left it.
- The "Prepare iPhone" guide starts with a step done on the PC: it checks the Apple Devices app and Apple's USB driver separately, opens the app if it is installed (or Microsoft Store if not) and keeps checking until the driver appears. While the driver is missing the step cannot be skipped.
- The guide summary fits the window without scrolling: the photo check and the settings reminder sit beside the list.
- The guide's progress bar is clickable: jump straight to any step you already passed or answered, also from the final summary.
- The guide's progress bar grows when you hover it and shows the name of the step it takes you to. It only opens steps you already reached, and its colors say how each one went: gray not reached yet, blue current, green done, amber skipped.
- The guide summary no longer cuts off its list in small windows; the page scrolls instead.
- Checks a sample photo and tells you whether the iPhone sends original HEIC files or slower converted ones.
- Optional auto reconnect: after one Windows administrator prompt, the app can restart a hung iPhone USB connection on its own.
- The installer installs for all users, and uninstalling also removes the auto reconnect permission.
- The Explore screen opens with the iPhone's last scan at once and checks for changes in the background, folder by folder, marking new files; you can pick files and continue before it ends. If the iPhone can't be opened when the copy starts, "The iPhone was disconnected" offers Retry and keeps your selection.
- The Result screen lists each copied folder with its files, size and OK / warning / failed counts, and only marks it "Safe to delete" when every file of that folder was copied and verified. Filter the folders with failures, retry only the failed files, open the report or the destination folder, and get a reminder to set the iPhone settings back.
- The Result screen puts "Open report" and "Open destination folder" next to the title, and the reminder comes before the folder list. "Auto-Lock" and "USB Accessories" in the reminder open a popup that shows how to set each one back. A long folder list now scrolls inside its table, so the buttons stay in view.
- Rollust now has a license: free for personal and commercial use, changes go only to the original repository, copies can't be shared, and anything that shows Rollust must name its repository.
- RustSave is now called Rollust. Your settings, saved scans, logs, theme and language move to the new name on first start (close RustSave first). Auto reconnect has to be turned on again once, and uninstalling also removes the old permission.
- A "Test" button next to "Sounds and notifications" plays the alert sound, shows a Windows notification and flashes the taskbar, and says what did not work.

### Fixed

- While a big video copies, the copy screen keeps counting its bytes, speed and time left instead of looking stuck until the file ends.
- "Open on GitHub" copies a long report before opening the browser, so it is really on the clipboard to paste; if a copy fails, the dialog says so.
- When checking the iPhone for changes takes long (often right after reconnecting it), the Explore screen says the iPhone is answering slowly.
- Counts of one read correctly ("1 archivo", "Se borró 1 archivo", "1 file") instead of the plural form, and the Result summary reads "0 fallos" / "1 aviso" instead of "0 fallo" / "1 avisos".
- A copy stopped by a lost iPhone now offers "Ver resultado" next to "Reintentar", so its partial result and the report are reachable.
- The reconnect notice now also asks to unlock the iPhone, since Windows does not see it while it is locked.
- A reloaded window no longer loses a running copy: the copy screen comes back with its progress (and its result once it ends), and an alert that already played does not play again.
- The Copy screen shows the total size and the time left instead of "NaN".
- Unplugging the iPhone during a copy now stops it with a lost-connection alert, instead of marking every remaining file as failed.
- The guide summary shows your connected iPhone with the same details as the Source screen, instead of a sample-photo check that often could not finish.
- In the light theme, text on blue, green and amber buttons and badges is white, so it reads clearly.
- Canon RAW photos (.CR3) copied from the iPhone no longer show a warning saying their extension does not match their content.
