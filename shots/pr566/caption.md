# pr566: Rename from metadata

Frames captured by /home/coder/tmp/cap/cap.js: one script, run once per
build against the same fixture folder, Chromium at 1280x800. "main" is the
build of main at 5c2b401, the base every one of these pull requests sits on.
The log under each heading is what that run reported, unedited.

## main

```
the menu offers: ["Move to trash","Picture in picture","Select"]
shot before-item-menu.png clip={"x":218,"y":506,"width":216,"height":152}
picked the tile night-walk.mp4
the bar offers: ["all","clear","trash","done","all","clear","trash","done"]
shot before-select-bar.png clip={"x":28,"y":32,"width":1209,"height":74}
the bar has a Rename button: 0
burst rename x8 at 90ms
the tiles now: ["night-walk.mp4","photo-00000.png","photo-00001.png","photo-00002.png","photo-00003.png","photo-00004.png","photo-00005.png","photo-00006.png","photo-00007.png"]
the folder now: ["night-walk.mp4","notes.txt","photo-00000.png","photo-00001.png","photo-00002.png","photo-00003.png","photo-00004.png","photo-00005.png","photo-00006.png","photo-00007.png"]
shot before-renamed.png clip={"x":0,"y":100,"width":1000,"height":420}
the panel says the name is: Namenight-walk.mp4
shot before-name.png clip={"x":881,"y":62,"width":380,"height":734}
page problems: []
```

## this branch

```
the menu offers: ["Move to trash","Rename","Picture in picture","Select"]
shot after-item-menu.png clip={"x":218,"y":506,"width":216,"height":188}
picked the tile night-walk.mp4
the bar offers: ["all","clear","trash","rename","done","all","clear","trash","rename","done"]
shot after-select-bar.png clip={"x":28,"y":32,"width":1209,"height":74}
the bar has a Rename button: 1
burst rename x8 at 90ms
the tiles now: ["2024-10-13 640x360.mp4","photo-00000.png","photo-00001.png","photo-00002.png","photo-00003.png","photo-00004.png","photo-00005.png","photo-00006.png","photo-00007.png"]
the folder now: ["2024-10-13 640x360.mp4","notes.txt","photo-00000.png","photo-00001.png","photo-00002.png","photo-00003.png","photo-00004.png","photo-00005.png","photo-00006.png","photo-00007.png"]
shot after-renamed.png clip={"x":0,"y":100,"width":1000,"height":420}
the panel says the name is: Name2024-10-13 640x360.mp4
shot after-name.png clip={"x":881,"y":62,"width":380,"height":734}
clip after-rename.gif 172032 bytes
page problems: []
```

## Files this run made

- before-item-menu.png (12069 bytes)
- before-select-bar.png (29378 bytes)
- before-renamed.png (93975 bytes)
- before-name.png (47887 bytes)
- after-item-menu.png (13582 bytes)
- after-select-bar.png (30435 bytes)
- after-renamed.png (84525 bytes)
- after-name.png (48551 bytes)
- after-rename.gif (172032 bytes)
