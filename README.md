# Screenshots for the open pull requests

This branch exists to hold the frames the pull request descriptions point at. It is an
orphan branch: it has no commits in common with `main`, it has no pull request, and it is
never merged. The code branches stay free of images, which is what the repository asks
for in `AGENTS.md`:

> The images live in the description only - attach them there, never commit them to the
> branch, so history stays small and the diff stays what a reviewer reads.

Layout: `shots/<pull request number>/`, with a `caption.md` in each folder saying what the
frames show and how they were made.

Why they are here rather than attached to the descriptions: GitHub's own attachment store
(used by drag-and-drop in the web UI) is cookie-and-CSRF only, so it cannot be reached by
the tooling that prepares these pull requests. A branch of the author's fork is the next
best thing: the pull request's own history is untouched, and the whole branch goes away
when the pull requests are merged.

Frames are made by one script, `/home/coder/tmp/cap/cap.js`, run once per build against
the same fixture folder: the repository's own browser harness (`serve`/`open` from
`pkg/gowebserver/template/browser.js`), generated PNGs and browser-recorded clips, and
Chromium at 1280x800. Nothing here is a real photo or a real folder listing. Each
`caption.md` carries the log of the run that made the frames next to it.

Two things to know when reading them:

- The gestures are synthetic. Drags, drops and the two-finger pinch are sent to the page
  by the script (a `DataTransfer` event for a drop, Chrome DevTools Protocol touch points
  for the pinch), which is also how the repository's browser tests drive the page.
- A few frames carry a small dark label under the picture in picture boxes ("PIP 1:
  resting"). Those words are drawn by the script from `video.paused`, because in those
  frames one video is lying exactly under another and its own play button is hidden. The
  site draws no such label.
