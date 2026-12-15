# pr573: Covered videos rest

Frames captured by /home/coder/tmp/cap/cap.js: one script, run once per
build against the same fixture folder, Chromium at 1280x800. "main" is the
build of main at 5c2b401, the base every one of these pull requests sits on.
The log under each heading is what that run reported, unedited.

## main

```
after lifting clip-0.webm, clip-1.webm: [{"x":40,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","Close"],"handles":0,"grips":1},{"x":439,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","Close"],"handles":0,"grips":1}]
two video PIPs, side by side: [{"x":40,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","Close"],"handles":0,"grips":1},{"x":439,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","Close"],"handles":0,"grips":1}]
shot before-side-by-side.png clip={"x":26,"y":272,"width":814,"height":290}
one exactly over the other: [{"x":40,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","Close"],"handles":0,"grips":1},{"x":40,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","Close"],"handles":0,"grips":1}]
shot before-covered.png clip={"x":26,"y":272,"width":415,"height":290}
dragged out: [{"x":40,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","Close"],"handles":0,"grips":1},{"x":384,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","Close"],"handles":0,"grips":1}]
shot before-uncovered.png clip={"x":26,"y":272,"width":759,"height":290}
under the slideshow: [{"x":40,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","Close"],"handles":0,"grips":1},{"x":384,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","Close"],"handles":0,"grips":1}]
shot before-slideshow.png
the slideshow gone: [{"x":40,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","Close"],"handles":0,"grips":1},{"x":384,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","Close"],"handles":0,"grips":1}]
burst cover x3 at 150ms
burst cover x3 at 150ms
burst cover x4 at 150ms
end of the clip: [{"x":40,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","Close"],"handles":0,"grips":1},{"x":383,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","Close"],"handles":0,"grips":1}]
clip before-cover.gif 120413 bytes
page problems: []
```

## this branch

```
after lifting clip-0.webm, clip-1.webm: [{"x":40,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","PIP sound","Full screen","Close"],"handles":8,"grips":1},{"x":439,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","PIP sound","Full screen","Close"],"handles":8,"grips":1}]
two video PIPs, side by side: [{"x":40,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","PIP sound","Full screen","Close"],"handles":8,"grips":1},{"x":439,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","PIP sound","Full screen","Close"],"handles":8,"grips":1}]
shot after-side-by-side.png clip={"x":26,"y":272,"width":814,"height":290}
one exactly over the other: [{"x":40,"y":286,"w":387,"h":218,"playing":false,"muted":true,"buttons":["Play","PIP sound","Full screen","Close"],"handles":8,"grips":1},{"x":40,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","PIP sound","Full screen","Close"],"handles":8,"grips":1}]
shot after-covered.png clip={"x":26,"y":272,"width":415,"height":290}
dragged out: [{"x":40,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","PIP sound","Full screen","Close"],"handles":8,"grips":1},{"x":384,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","PIP sound","Full screen","Close"],"handles":8,"grips":1}]
shot after-uncovered.png clip={"x":26,"y":272,"width":759,"height":290}
under the slideshow: [{"x":40,"y":286,"w":387,"h":218,"playing":false,"muted":true,"buttons":["Play","PIP sound","Full screen","Close"],"handles":8,"grips":1},{"x":384,"y":286,"w":387,"h":218,"playing":false,"muted":true,"buttons":["Play","PIP sound","Full screen","Close"],"handles":8,"grips":1}]
shot after-slideshow.png
the slideshow gone: [{"x":40,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","PIP sound","Full screen","Close"],"handles":8,"grips":1},{"x":384,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","PIP sound","Full screen","Close"],"handles":8,"grips":1}]
burst cover x3 at 150ms
burst cover x3 at 150ms
burst cover x4 at 150ms
end of the clip: [{"x":40,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","PIP sound","Full screen","Close"],"handles":8,"grips":1},{"x":383,"y":286,"w":387,"h":218,"playing":true,"muted":true,"buttons":["Pause","PIP sound","Full screen","Close"],"handles":8,"grips":1}]
clip after-cover.gif 112801 bytes
page problems: []
```

## Files this run made

- before-side-by-side.png (17525 bytes)
- before-covered.png (12352 bytes)
- before-uncovered.png (17639 bytes)
- before-slideshow.png (40744 bytes)
- before-cover.gif (120413 bytes)
- after-side-by-side.png (16005 bytes)
- after-covered.png (12226 bytes)
- after-uncovered.png (18533 bytes)
- after-slideshow.png (41117 bytes)
- after-cover.gif (112801 bytes)
