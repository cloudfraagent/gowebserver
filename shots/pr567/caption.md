# pr567: New folder from a selection

Frames captured by /home/coder/tmp/cap/cap.js: one script, run once per
build against the same fixture folder, Chromium at 1280x800. "main" is the
build of main at 5c2b401, the base every one of these pull requests sits on.
The log under each heading is what that run reported, unedited.

## main

```
picked the tile Trip-01.png
picked the tile Trip-02.png
picked the tile Trip-03.png
the bar offers: ["all","clear","trash","done","all","clear","trash","done"]
shot before-select-bar.png clip={"x":30,"y":52,"width":1205,"height":70}
the bar has a New folder button: 0
burst mkdir x7 at 110ms
names after: ["Other.png","Trip-01.png","Trip-02.png","Trip-03.png"]
the folder now holds: ["Other.png","Trip-01.png","Trip-02.png","Trip-03.png"]
shot before-folder.png
page problems: []
```

## this branch

```
picked the tile Trip-01.png
picked the tile Trip-02.png
picked the tile Trip-03.png
the bar offers: ["all","clear","trash","mkdir","done","all","clear","trash","mkdir","done"]
shot after-select-bar.png clip={"x":30,"y":52,"width":1205,"height":70}
the bar has a New folder button: 1
the sheet suggests: Trip
shot after-mkdir-sheet.png
burst mkdir x7 at 110ms
names after: ["Other.png"]
the folder now holds: ["Other.png","Trip"]
shot after-folder.png
clip after-mkdir.gif 92435 bytes
page problems: []
```

## Files this run made

- before-select-bar.png (10099 bytes)
- before-folder.png (192441 bytes)
- after-select-bar.png (11359 bytes)
- after-mkdir-sheet.png (136140 bytes)
- after-folder.png (83407 bytes)
- after-mkdir.gif (92435 bytes)
