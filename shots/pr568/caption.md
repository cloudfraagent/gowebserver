# pr568 - the captures

Two runs, the same gesture, one on each side of the review.

## The branch now

`pkg/gowebserver/template/custom-index/browser/upload.browser.js`, run as its
own test suite, with `UPLOAD_SCREENSHOTS=dir`, Chromium, the page 780x780 CSS
pixels at `deviceScaleFactor 2`, `-write.enabled -write.upload.enabled`, and
the upload throttled to 300 kB/s over CDP so a meter is caught part way up:

```
PATH=.../node-v22.21.1-linux-x64/bin PATH=$PATH \
  NODE_PATH=build/toolchain/linux-x86_64/playwright-1.66.0/node/node_modules \
  PLAYWRIGHT_BROWSERS_PATH=.../browsers \
  GOWEBSERVER=build/bin/linux/amd64/gowebserver BROWSER=chromium \
  UPLOAD_SCREENSHOTS=... node --test --test-concurrency=1 \
  pkg/gowebserver/template/custom-index/browser/upload.browser.js
```

Chromium 5 tests, 5 pass. Every file here of the `now-` names came out of that
run; the GIFs are its frames at 10-12 fps, 900 px wide. A drop is 400 kB of
text (`chilly.txt`) or 1.2 MB of a photo (`aaa-hotel.jpg`), so at 300 kB/s the
meter spends several seconds on its way up and the frames catch it there. Each
upload test gets its own page (`p.reload()`) and its own hold of the `?upload`
route, so the in-flight state it asserts is the one it started.

| file | what it is |
| --- | --- |
| `now-list.gif` | one drop into the file list, all of it: the row opening between charlie.txt and delta.txt, the rows below sliding down for it, the meter climbing from the bottom, then the entry posted up into its place and the card reading "Added to this folder" (17 frames) |
| `now-midfill.png` | the same drop half way: the words in the row and in the card the same, the meter part way up the row |
| `now-solid.png` | after it landed: a row like any other file's, with its link and its size |
| `now-tiles.gif` | a photo dropped on the photos: the tile springs in first among the two, the photos beside it make room, its meter fills from the bottom (18 frames) |
| `now-tile-fill.png` | that tile part way up: the folder's own photo icon as the stand-in, drawn as an outline like the page's other icons, its meter climbing behind it |
| `now-tiles-cancel.gif` | the same tile's Cancel: the tile shrinks away and the grid closes back over its place (8 frames) |
| `now-batches.gif` | two drops at once: four skeletons held together, the second batch's `echo.txt` joining as `echo_1.txt` because the folder already has that name, nothing refused (20 frames) |
| `now-refused.png` | a file the server won't take (60 kB against `-write.upload.maxbytes=1000`): the row keeps its place, red, `big` in words, until the panel closes |

## Before the review's fixes

The same folder, the same throttled drop, on the branch as it was at b900a76
(`-write.upload.delay=2s`), driven by the same shape of script:

```
GOWEBSERVER=<the b900a76 build> node anim.js OUT -write.upload.delay=2s
```

`then-wait.gif` is that drop. The levels the page was showing, one look at a
time from inside the page:

```
8% Sending 8% | 25% Sending 25% | 41% Sending 41% | 66% Sending 66%
78% Sending 78% | 94% Sending 94% | 100% Adds in 0:02 (seven looks, the row
still a skeleton) | 100% Adding (five looks) | the row goes solid
```

That stretch of full meter and nothing happening is what the first line of the
review asked to go away. It is gone: on the branch now, the last byte and the
join are the same moment (`now-list.gif`'s last two seconds).

## The drop itself, main against the branch

`/home/coder/tmp/cap/cap.js 568`, once per build, same fixture folder, same
gesture (a real `DataTransfer` carrying a real clip, dispatched at `body`),
Chromium at 1280x800, `after-*` at `deviceScaleFactor 2` and scaled back to
1240 px wide so the pair lines up:

```
GOWEBSERVER=<main at 5c2b401>            OUT=... LABEL=before node cap.js 568
GOWEBSERVER=<this branch, 61aa175> OUT=... LABEL=after  node cap.js 568
```

`before-dropped.png`, `before-clash.png` and `before-drag-over.png` are byte
for byte the same file (81,654 bytes): `main` has no drop target and nothing
changes. The `after-*` frames and `after-drop.gif` are re-shot from the branch
as it stands, so they show the file joining at once and being posted up, not
the staged upload this branch removed. What both runs read off their own pages
and folders, from their `*-568.log.json`:

```
main         what the page offers for a drop:
             {"dropTarget":0,"shown":0,"fileInput":0}
             the folder holds: ["clip-0.webm","sea-clip.webm"]
             the page shows:   ["clip-0.webm","sea-clip.webm"]
this branch  what the page offers for a drop:
             {"dropTarget":1,"shown":1,"words":"Drop files to add them here","fileInput":0}
             the folder holds: [".gowebserver","clip-0.webm","sea-clip.webm","sea-clip_1.webm"]
             the page shows:   ["clip-0.webm","sea-clip.webm","sea-clip_1.webm"]
             after the clash the folder holds:
             [".gowebserver","clip-0.webm","sea-clip.webm","sea-clip_1.webm","sea-clip_2.webm"]
             and the page shows: the same four
             page problems: []
```

`.gowebserver` is in the folder listing of the branch because that is where the
spool sits (`cap.js` reads the directory itself); after each upload its own
`staging/ID` directory is gone, and what is left is the empty hidden folder the
server makes at start.
