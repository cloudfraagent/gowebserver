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
run; the GIFs are its frames at 10-12 fps, 900 px wide.

| file | what it is |
| --- | --- |
| `now-list.gif` | one drop into the file list, all of it: the row opening between charlie.txt and delta.txt, the rows below sliding down for it, the meter climbing from the bottom, then the entry posted up into its place and the card reading "Added to this folder" |
| `now-midfill.png` | the same drop half way: `Sending 66%` in the row and in the card, the meter two thirds up the row |
| `now-solid.png` | after it landed: a row like any other file's, with its link and its size |
| `now-tiles.gif` | a photo dropped on the photos: the tile springs in first among the two, the photos beside it make room, its meter fills from the bottom |
| `now-glyph.png` | that tile, close: the folder's own photo icon as the stand-in, the meter at 71% |
| `now-tiles-cancel.gif` | the same tile's Cancel: the tile shrinks away and the grid closes back over its place |
| `now-batches.gif` | two drops at once: four skeletons held together, the second batch's `echo.txt` joining as `echo_1.txt` because the folder already has that name, nothing refused |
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

Older frames, from the first version of this pull request: the folder page with
a file held over it, and after the drops, on `main` at 5c2b401 and on the
branch. `before-dropped.png`, `before-clash.png` and `before-drag-over.png` are
byte for byte the same file (23,816 bytes): `main` has no drop target and
nothing changes. `after-drag-over.png` is the branch's drop target, which is
still what it draws. The `after-dropped.png`, `after-clash.png` and
`after-drop.gif` of that run show the staged upload this branch has since
removed; `now-*` above is how the same drops look now.
