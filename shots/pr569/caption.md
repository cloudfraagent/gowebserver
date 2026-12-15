# pr569: A PIP to full screen

Frames captured by /home/coder/tmp/cap/cap.js: one script, run once per
build against the same fixture folder, Chromium at 1280x800. "main" is the
build of main at 5c2b401, the base every one of these pull requests sits on.
The log under each heading is what that run reported, unedited.

## main

```
after lifting photo-00002.png, photo-00003.png: [{"x":436,"y":628,"w":194,"h":146,"playing":false,"muted":false,"buttons":["Close"],"handles":0,"grips":1},{"x":635,"y":628,"w":194,"h":146,"playing":false,"muted":false,"buttons":["Close"],"handles":0,"grips":1}]
two PIPs: [{"x":436,"y":628,"w":194,"h":146,"playing":false,"muted":false,"buttons":["Close"],"handles":0,"grips":1},{"x":635,"y":628,"w":194,"h":146,"playing":false,"muted":false,"buttons":["Close"],"handles":0,"grips":1}]
shot before-pips.png clip={"x":422,"y":614,"width":421,"height":174}
page problems: []
```

## this branch

```
after lifting photo-00002.png, photo-00003.png: [{"x":436,"y":628,"w":194,"h":146,"playing":false,"muted":false,"buttons":["Full screen","Close"],"handles":0,"grips":1},{"x":635,"y":628,"w":194,"h":146,"playing":false,"muted":false,"buttons":["Full screen","Close"],"handles":0,"grips":1}]
two PIPs: [{"x":436,"y":628,"w":194,"h":146,"playing":false,"muted":false,"buttons":["Full screen","Close"],"handles":0,"grips":1},{"x":635,"y":628,"w":194,"h":146,"playing":false,"muted":false,"buttons":["Full screen","Close"],"handles":0,"grips":1}]
shot after-pips.png clip={"x":422,"y":614,"width":421,"height":174}
burst full x10 at 90ms
the slideshow is open, PIPs left: 0
shot after-slideshow.png
after the slideshow: []
clip after-full.gif 1012403 bytes
page problems: []
```

## Files this run made

- before-pips.png (103345 bytes)
- after-pips.png (103288 bytes)
- after-slideshow.png (625863 bytes)
- after-full.gif (1012403 bytes)
