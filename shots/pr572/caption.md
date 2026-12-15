# pr572: Pinch a PIP

Frames captured by /home/coder/tmp/cap/cap.js: one script, run once per
build against the same fixture folder, Chromium at 1280x800. "main" is the
build of main at 5c2b401, the base every one of these pull requests sits on.
The log under each heading is what that run reported, unedited.

## main

```
after lifting photo-00002.png: [{"x":436,"y":628,"w":194,"h":146,"playing":false,"muted":false,"buttons":["Close"],"handles":0,"grips":1}]
one PIP, before the pinch: [{"x":436,"y":628,"w":194,"h":146,"playing":false,"muted":false,"buttons":["Close"],"handles":0,"grips":1}]
the PIP is 194 wide; the most a pinch gives is half the window
the pinch: []
after letting go: PIPs=1 slideshow open=false
shot before-after-pinch.png
clip before-pinch.gif 606974 bytes
a PIP for the cancelled pinch: [{"x":556,"y":628,"w":194,"h":146,"playing":false,"muted":false,"buttons":["Close"],"handles":0,"grips":1}]
the cancelled pinch: []
after the cancel: PIPs=1 slideshow open=false
where the PIP ended up: [{"x":578,"y":628,"w":194,"h":146,"playing":false,"muted":false,"buttons":["Close"],"handles":0,"grips":1}]
shot before-after-cancel.png
clip before-back.gif 171884 bytes
page problems: []
```

## this branch

```
after lifting photo-00002.png: [{"x":436,"y":628,"w":194,"h":146,"playing":false,"muted":false,"buttons":["Full screen","Close"],"handles":8,"grips":1}]
one PIP, before the pinch: [{"x":436,"y":628,"w":194,"h":146,"playing":false,"muted":false,"buttons":["Full screen","Close"],"handles":8,"grips":1}]
the PIP is 194 wide; the most a pinch gives is half the window
the pinch: []
after letting go: PIPs=0 slideshow open=true
shot after-after-pinch.png
clip after-pinch.gif 857537 bytes
after lifting photo-00003.png: [{"x":635,"y":325,"w":194,"h":146,"playing":false,"muted":false,"buttons":["Full screen","Close"],"handles":8,"grips":1}]
a PIP for the cancelled pinch: [{"x":635,"y":325,"w":194,"h":146,"playing":false,"muted":false,"buttons":["Full screen","Close"],"handles":8,"grips":1}]
the cancelled pinch: []
after the cancel: PIPs=1 slideshow open=false
where the PIP ended up: [{"x":564,"y":270,"w":337,"h":253,"playing":false,"muted":false,"buttons":["Full screen","Close"],"handles":8,"grips":1}]
shot after-after-cancel.png
clip after-back.gif 326476 bytes
page problems: []
```

## Files this run made

- before-after-pinch.png (385892 bytes)
- before-pinch.gif (606974 bytes)
- before-after-cancel.png (385755 bytes)
- before-back.gif (171884 bytes)
- after-after-pinch.png (637052 bytes)
- after-pinch.gif (857537 bytes)
- after-after-cancel.png (523974 bytes)
- after-back.gif (326476 bytes)
