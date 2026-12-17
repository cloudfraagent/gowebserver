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
the Name row offers a pencil: 0
the folder now holds: ["night-walk.mp4","notes.txt","photo-00000.png","photo-00001.png","photo-00002.png","photo-00003.png","photo-00004.png","photo-00005.png","photo-00006.png","photo-00007.png"]
page problems: []
```

## this branch

```
the menu offers: ["Move to trash","Rename","Picture in picture","Select"]
shot after-item-menu.png clip={"x":218,"y":506,"width":216,"height":188}
the Rename item as the page paints it: {"href":"#ui-rename","color":"oklch(0.53 0.223482 258.419)","glyph":{"x":250,"y":573,"w":18,"h":18},"pen":"no .p-pen to reach","anims":[]}
shot after-rename-item.png clip={"x":226,"y":552,"width":200,"height":60}
the glyph box inside it: {"x":250,"y":573,"w":18,"h":18}
the pencil, frame by frame: [null,null,null,null,null,null,null,null,null,null,null,null,null]
frames pen x13 at 55ms, clip={"x":226,"y":552,"width":200,"height":60}
clip after-pen.gif 70201 bytes
the pencil at 140px, the hover rule's --pen set, 12 frames at 60ms
shot after-pen-big.png clip={"x":18,"y":18,"width":178,"height":178}
clip after-penbig.gif 267453 bytes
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
clip after-rename.gif 199825 bytes
the Name row offers a pencil: 1
the row that holds it: {"name":"2024-10-13 640x360.mp4","clip":{"x":900,"y":434,"width":346,"height":58}}
typed frame 0: {"input":null,"selection":null,"name":"2024-10-13 640x360.mp4"}
typed frame 1: {"input":null,"selection":null,"name":"2024-10-13 640x360.mp4"}
typed frame 2: {"input":"2024-10-13 640x360.mp4","selection":[0,18],"name":null}
typed frame 3: {"input":"2024-10-13 640x360.mp4","selection":[0,18],"name":null}
typed frame 4: {"input":"night walk.mp4","selection":[10,10],"name":null}
typed frame 5: {"input":"night walk.mp4","selection":[10,10],"name":null}
typed frame 6: {"input":null,"selection":null,"name":"night walk.mp4"}
typed frame 7: {"input":null,"selection":null,"name":"night walk.mp4"}
typed frame 8: {"input":null,"selection":null,"name":"night walk.mp4"}
clip after-typed.gif 59665 bytes
the panel says the name is now: Namenight walk.mp4
the slide shows: undefined
the tiles now: ["night walk.mp4","photo-00000.png","photo-00001.png","photo-00002.png","photo-00003.png","photo-00004.png","photo-00005.png","photo-00006.png","photo-00007.png"]
shot after-typed-name.png clip={"x":881,"y":62,"width":380,"height":734}
the folder now holds: ["night walk.mp4","notes.txt","photo-00000.png","photo-00001.png","photo-00002.png","photo-00003.png","photo-00004.png","photo-00005.png","photo-00006.png","photo-00007.png"]
page problems: []
```

## Files this run made

- before-item-menu.png (12086 bytes)
- before-select-bar.png (28846 bytes)
- before-renamed.png (93851 bytes)
- before-name.png (47934 bytes)
- after-item-menu.png (13586 bytes)
- after-rename-item.png (2899 bytes)
- after-pen.gif (70201 bytes)
- after-pen-big.png (4369 bytes)
- after-penbig.gif (267453 bytes)
- after-select-bar.png (30385 bytes)
- after-renamed.png (84572 bytes)
- after-name.png (48788 bytes)
- after-rename.gif (199825 bytes)
- after-typed.gif (59665 bytes)
- after-typed-name.png (44983 bytes)

## The two frames the page did not produce itself

- `pencil-shapes.png` is drawn by /home/coder/tmp/cap/icon566.js, not
  captured off the running site: it pastes the `<symbol id="ui-rename">`
  path data out of the branch's `custom-index.html` and out of the version
  the pull request had when it opened, and draws both at the sizes the site
  uses with the site's own stroke (fill none, stroke-width 1.8, round
  caps). The words in it are the script's.
- `after-pen-big.png` and `after-penbig.gif` are the same symbol the menu
  draws, `#ui-rename`, put in a 140px box by the capture and given the
  `--pen` property that the hover rule sets. Only the size is the
  capture's: the paths, the class and the animation are the page's own,
  which is why the swing can be seen at all. `after-pen.gif` is the same
  swing at the menu's 18px, in the open menu, with nothing added.
