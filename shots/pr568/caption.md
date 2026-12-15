# pr568: Drop files on the page

Frames captured by /home/coder/tmp/cap/cap.js: one script, run once per
build against the same fixture folder, Chromium at 1280x800. "main" is the
build of main at 5c2b401, the base every one of these pull requests sits on.
The log under each heading is what that run reported, unedited.

## main

```
what the page offers for a drop: {"dropTarget":0,"shown":0,"fileInput":0}
shot before-drag-over.png clip={"x":0,"y":60,"width":1000,"height":420}
burst drop x3 at 200ms
burst drop x4 at 300ms
the folder holds: ["clip-0.webm","sea-clip.webm"]
the page shows: ["clip-0.webm","sea-clip.webm"]
shot before-dropped.png clip={"x":0,"y":60,"width":1000,"height":420}
after the clash the folder holds: ["clip-0.webm","sea-clip.webm"]
and the page shows: ["clip-0.webm","sea-clip.webm"]
shot before-clash.png clip={"x":0,"y":60,"width":1000,"height":420}
main keeps its upload endpoint but its listing never sees a drop; no clip
page problems: []
```

## this branch

```
what the page offers for a drop: {"dropTarget":1,"shown":1,"words":"Drop files to add them here","fileInput":0}
shot after-drag-over.png clip={"x":0,"y":60,"width":1000,"height":420}
burst drop x3 at 200ms
burst drop x4 at 300ms
the folder holds: [".gowebserver","clip-0.webm","sea-clip.webm","sea-clip_1.webm"]
the page shows: ["clip-0.webm","sea-clip_1.webm","sea-clip.webm"]
shot after-dropped.png clip={"x":0,"y":60,"width":1000,"height":420}
after the clash the folder holds: [".gowebserver","clip-0.webm","sea-clip.webm","sea-clip_1.webm","sea-clip_2.webm"]
and the page shows: ["clip-0.webm","sea-clip_1.webm","sea-clip_2.webm","sea-clip.webm"]
shot after-clash.png clip={"x":0,"y":60,"width":1000,"height":420}
clip after-drop.gif 88847 bytes
page problems: []
```

## Files this run made

- before-drag-over.png (23816 bytes)
- before-dropped.png (23816 bytes)
- before-clash.png (23816 bytes)
- after-drag-over.png (35291 bytes)
- after-dropped.png (25772 bytes)
- after-clash.png (25545 bytes)
- after-drop.gif (88847 bytes)
