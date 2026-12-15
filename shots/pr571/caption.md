# pr571: Handles on every edge

Frames captured by /home/coder/tmp/cap/cap.js: one script, run once per
build against the same fixture folder, Chromium at 1280x800. "main" is the
build of main at 5c2b401, the base every one of these pull requests sits on.
The log under each heading is what that run reported, unedited.

## main

```
after lifting photo-00002.png: [{"x":436,"y":628,"w":194,"h":146,"playing":false,"muted":false,"buttons":["Close"],"handles":0,"grips":1}]
one PIP: [{"x":436,"y":628,"w":194,"h":146,"playing":false,"muted":false,"buttons":["Close"],"handles":0,"grips":1}]
shot before-east-edge.png clip={"x":610,"y":608,"width":46,"height":186}
shot before-pip.png clip={"x":420,"y":612,"width":226,"height":178}
the element at that point: img.ready
after the east drag: [{"x":556,"y":628,"w":194,"h":146,"playing":false,"muted":false,"buttons":["Close"],"handles":0,"grips":1}]
the width went 194 to 194, the left went 436 to 556
shot before-widened.png clip={"x":540,"y":612,"width":226,"height":178}
clip before-resize.gif 1458807 bytes
page problems: []
```

## this branch

```
after lifting photo-00002.png: [{"x":436,"y":628,"w":194,"h":146,"playing":false,"muted":false,"buttons":["Full screen","Close"],"handles":8,"grips":1}]
one PIP: [{"x":436,"y":628,"w":194,"h":146,"playing":false,"muted":false,"buttons":["Full screen","Close"],"handles":8,"grips":1}]
shot after-east-edge.png clip={"x":610,"y":608,"width":46,"height":186}
shot after-pip.png clip={"x":420,"y":612,"width":226,"height":178}
the element at that point: span.pip-h
after the east drag: [{"x":436,"y":554,"w":314,"h":236,"playing":false,"muted":false,"buttons":["Full screen","Close"],"handles":8,"grips":1}]
the width went 194 to 314, the left went 436 to 436
shot after-widened.png clip={"x":420,"y":538,"width":346,"height":268}
clip after-resize.gif 1534692 bytes
page problems: []
```

## Files this run made

- before-east-edge.png (11747 bytes)
- before-pip.png (56432 bytes)
- before-widened.png (57885 bytes)
- before-resize.gif (1458807 bytes)
- after-east-edge.png (11747 bytes)
- after-pip.png (56432 bytes)
- after-widened.png (101920 bytes)
- after-resize.gif (1534692 bytes)
