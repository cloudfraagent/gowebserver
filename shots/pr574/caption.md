# pr574: The bubble lifts, it does not rock

Frames captured by /home/coder/tmp/cap/cap.js: one script, run once per
build against the same fixture folder, Chromium at 1280x800. "main" is the
build of main at 5c2b401, the base every one of these pull requests sits on.
The log under each heading is what that run reported, unedited.

## main

```
strips: Aa=3 Ab=3 Trip=4
hovering picture 4 of Trip (4 pictures ready)
the pointer is on the bubble: {"grab":true,"rotate":"-2.47462deg","translate":"0px -2.77696px","anim":"bubble-jiggle 0.6s"}
the bubble, frame by frame: [{"t":2347,"x":608.6,"y":165.1,"w":324.1,"rotate":"1.1293deg","anim":"bubble-jiggle@undefined"},{"t":2478,"x":603.4,"y":165.2,"w":324,"rotate":"-1.08447deg","anim":"bubble-jiggle@undefined"},{"t":2592,"x":608.3,"y":166.6,"w":322.1,"rotate":"0.566039deg","anim":"bubble-jiggle@undefined"},{"t":2710,"x":608,"y":168.1,"w":320.1,"rotate":"0.0350658deg","anim":"bubble-jiggle@undefined"},{"t":2828,"x":608,"y":168.2,"w":320,"rotate":"none","anim":"bubble-jiggle@undefined"},{"t":2941,"x":608,"y":168.2,"w":320,"rotate":"none","anim":"bubble-jiggle@undefined"},{"t":3058,"x":608,"y":168.2,"w":320,"rotate":"none","anim":"bubble-jiggle@undefined"},{"t":3173,"x":608,"y":168.2,"w":320,"rotate":"none","anim":"bubble-jiggle@undefined"},{"t":3273,"x":608,"y":168.2,"w":320,"rotate":"none","anim":"bubble-jiggle@undefined"},{"t":3375,"x":608,"y":168.2,"w":320,"rotate":"none","anim":"bubble-jiggle@undefined"},{"t":3490,"x":608,"y":168.2,"w":320,"rotate":"none","anim":"bubble-jiggle@undefined"},{"t":3593,"x":608,"y":168.2,"w":320,"rotate":"none","anim":"bubble-jiggle@undefined"},{"t":3707,"x":608,"y":168.2,"w":320,"rotate":"none","anim":"bubble-jiggle@undefined"},{"t":3808,"x":608,"y":168.2,"w":320,"rotate":"none","anim":"bubble-jiggle@undefined"}]
shot before-bubble-rock.png is frame 0, 1.1293deg
shot before-bubble.png clip={"x":584,"y":137,"width":368,"height":271}
clip before-bubble.gif 879285 bytes
page problems: []
```

## this branch

```
strips: Aa=3 Ab=3 Trip=4
hovering picture 4 of Trip (4 pictures ready)
the pointer is on the bubble: {"grab":true,"rotate":"none","translate":"0px -2.77683px","anim":"none 0s"}
the bubble, frame by frame: [{"t":2396,"x":608,"y":168.2,"w":320,"rotate":"none","anim":"none@undefined"},{"t":2510,"x":608,"y":168.2,"w":320,"rotate":"none","anim":"none@undefined"},{"t":2628,"x":608,"y":168.2,"w":320,"rotate":"none","anim":"none@undefined"},{"t":2745,"x":608,"y":168.2,"w":320,"rotate":"none","anim":"none@undefined"},{"t":2859,"x":608,"y":168.2,"w":320,"rotate":"none","anim":"none@undefined"},{"t":2959,"x":608,"y":168.2,"w":320,"rotate":"none","anim":"none@undefined"},{"t":3060,"x":608,"y":168.2,"w":320,"rotate":"none","anim":"none@undefined"},{"t":3158,"x":608,"y":168.2,"w":320,"rotate":"none","anim":"none@undefined"},{"t":3261,"x":608,"y":168.2,"w":320,"rotate":"none","anim":"none@undefined"},{"t":3361,"x":608,"y":168.2,"w":320,"rotate":"none","anim":"none@undefined"},{"t":3478,"x":608,"y":168.2,"w":320,"rotate":"none","anim":"none@undefined"},{"t":3595,"x":608,"y":168.2,"w":320,"rotate":"none","anim":"none@undefined"},{"t":3708,"x":608,"y":168.2,"w":320,"rotate":"none","anim":"none@undefined"},{"t":3810,"x":608,"y":168.2,"w":320,"rotate":"none","anim":"none@undefined"}]
shot after-bubble-rock.png: never off straight (rotate none)
shot after-bubble.png clip={"x":584,"y":137,"width":368,"height":271}
clip after-bubble.gif 339987 bytes
page problems: []
```

## Files this run made

- before-bubble-rock.png (52146 bytes)
- before-bubble.png (48309 bytes)
- before-bubble.gif (879285 bytes)
- after-bubble-rock.png (48578 bytes)
- after-bubble.png (48309 bytes)
- after-bubble.gif (339987 bytes)
