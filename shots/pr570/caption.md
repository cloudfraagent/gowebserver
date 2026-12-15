# pr570: Whose sound

Frames captured by /home/coder/tmp/cap/cap.js: one script, run once per
build against the same fixture folder, Chromium at 1280x800. "main" is the
build of main at 5c2b401, the base every one of these pull requests sits on.
The log under each heading is what that run reported, unedited.

## main

```
the toolbar has a sound button: null
shot before-toolbar.png clip={"x":0,"y":0,"width":1280,"height":110}
after lifting clip-0.webm, clip-1.webm: [{"x":40,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","Close"],"handles":0,"grips":1},{"x":439,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","Close"],"handles":0,"grips":1}]
two video PIPs, sound off: [{"x":40,"y":286,"w":387,"h":218,"playing":false,"muted":true,"buttons":["Play","Close"],"handles":0,"grips":1},{"x":439,"y":286,"w":387,"h":218,"playing":false,"muted":true,"buttons":["Play","Close"],"handles":0,"grips":1}]
shot before-sound-off.png clip={"x":14,"y":260,"width":838,"height":270}
sound buttons on this build: toolbar=0 on a PIP=0
after the toolbar button: [{"x":40,"y":286,"w":387,"h":218,"playing":false,"muted":true,"buttons":["Play","Close"],"handles":0,"grips":1},{"x":439,"y":286,"w":387,"h":218,"playing":false,"muted":true,"buttons":["Play","Close"],"handles":0,"grips":1}]
shot before-sound-on.png clip={"x":14,"y":260,"width":838,"height":270}
page problems: []
```

## this branch

```
the toolbar has a sound button: {"label":"PIP sound","pressed":"false"}
shot after-toolbar.png clip={"x":0,"y":0,"width":1280,"height":110}
after lifting clip-0.webm, clip-1.webm: [{"x":40,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","PIP sound","Full screen","Close"],"handles":0,"grips":1},{"x":439,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","PIP sound","Full screen","Close"],"handles":0,"grips":1}]
two video PIPs, sound off: [{"x":40,"y":286,"w":387,"h":218,"playing":false,"muted":true,"buttons":["Play","PIP sound","Full screen","Close"],"handles":0,"grips":1},{"x":439,"y":286,"w":387,"h":218,"playing":false,"muted":true,"buttons":["Play","PIP sound","Full screen","Close"],"handles":0,"grips":1}]
shot after-sound-off.png clip={"x":14,"y":260,"width":838,"height":270}
sound buttons on this build: toolbar=1 on a PIP=1
after the toolbar button: [{"x":40,"y":286,"w":387,"h":218,"playing":false,"muted":true,"buttons":["Play","PIP sound","Full screen","Close"],"handles":0,"grips":1},{"x":439,"y":286,"w":387,"h":218,"playing":false,"muted":false,"buttons":["Play","PIP sound","Full screen","Close"],"handles":0,"grips":1}]
shot after-sound-on.png clip={"x":14,"y":260,"width":838,"height":270}
the PIP has its own sound button: 1 of them
after the PIP button: [{"x":40,"y":286,"w":387,"h":218,"playing":false,"muted":true,"buttons":["Play","PIP sound","Full screen","Close"],"handles":0,"grips":1},{"x":439,"y":286,"w":387,"h":218,"playing":false,"muted":true,"buttons":["Play","PIP sound","Full screen","Close"],"handles":0,"grips":1}]
shot after-sound-moved.png clip={"x":14,"y":260,"width":838,"height":270}
burst sound x8 at 90ms
after the toolbar button again: [{"x":40,"y":286,"w":387,"h":218,"playing":false,"muted":false,"buttons":["Play","PIP sound","Full screen","Close"],"handles":0,"grips":1},{"x":439,"y":286,"w":387,"h":218,"playing":false,"muted":true,"buttons":["Play","PIP sound","Full screen","Close"],"handles":0,"grips":1}]
clip after-sound.gif 24127 bytes
page problems: []
```

## Files this run made

- before-toolbar.png (8272 bytes)
- before-sound-off.png (13491 bytes)
- before-sound-on.png (13491 bytes)
- after-toolbar.png (8391 bytes)
- after-sound-off.png (13491 bytes)
- after-sound-on.png (13025 bytes)
- after-sound-moved.png (15497 bytes)
- after-sound.gif (24127 bytes)
