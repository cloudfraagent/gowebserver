# PR #567 - the selection into a new folder

Both sides were driven by the same script (`/home/coder/tmp/cap/cap.js 567`),
in the same Chromium at 1280x800, over the same folder of five items
(`Beach`, `Other.png`, `Trip-01.png`, `Trip-02.png`, `Trip-03.png`), with the
same clicks: open the select mode, pick the three `Trip` photos. main is
`e5e13bd` (`-write.enabled -write.delete.enabled -write.rename.enabled`); the
branch is `a6f0b54` (the same flags plus `-write.mkdir.enabled`). What each
page answered is in `before-567.log.json` and `after-567.log.json` here.

| file | what it shows |
| --- | --- |
| `before-folder-menu.png` | main: the folder `Beach`'s menu - Move to trash, Select. No rule names a folder, so nothing names it. |
| `after-folder-menu.png` | the branch: the same menu with Rename between them, because a folder's name can be typed. |
| `before-select-bar.png` | main's select bar over three photos: Select all, Clear, Trash, Rename, Done. |
| `after-select-bar.png` | the branch's bar: the same plus New folder. |
| `before-select-page.png`, `after-select-page.png` | the whole page at that moment, three tiles chosen. |
| `after-bundling.png` | one click after New folder: the new row springs into the list under `Beach` and its three pictures are in its filmstrip - that's where the chosen tiles went. |
| `after-bundling.gif` | the move itself, 20 frames of the clip above, from the click to the name field open: the photos fly out of the Photos grid and into the new row's strip, which pops as they land. |
| `after-typed-name.png` | the row's name as a field in place, `holiday` typed over the suggested `Trip`, the strip still holding what moved. |
| `before-folder.png` | main after the same clicks: the four items are where they were (no New folder to click). |
| `after-folder.png` | the branch after Enter: the list holds `Beach`, `holiday`, `Other.png`, and the folder on disk holds the three `Trip` photos. |
