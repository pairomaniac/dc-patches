# Racing Simulation 2: Monaco Grand Prix Online

**monaco-delayfix.xdelta** fixes the lag where everyone else on the track is
almost a second behind where they really are, even on a perfect connection.

The bug is in the game, not the server. The game draws the other cars
slightly in the past on purpose, so that they move smoothly. To decide how
far back, it looks at the last five updates it got from each car, but it
checks the oldest one instead of the newest. So it thinks your connection is
much slower than it is. The patch makes it check the newest.

| | Before | After |
| --- | --- | --- |
| Two Flycast players on a local network, measured | 0.8 s | 0.15 s |
| A connection with 150 ms of delay, calculated | 0.95 s | 0.3 s |

You only need to patch your own disc. It works even if the others in the race
haven't, but then only you see the difference. Nothing you send changes, so it
should work with the live server as it is.

## Your dump

The patch is for `track21.bin` from a GDI with 2352-byte sectors:

| | SHA-1 |
| --- | --- |
| Original | `1716d5baa19cf7188c827e1848de3af38d49a271` |
| Patched | `76ab7ed1c3435de62e0ecd28ff6232518966cb2b` |

[Applying a patch](../README.md#applying-a-patch) has the steps.

## What has been tested

So far, two players in Flycast on a local server, driving slowly near the
grid. Nobody has tried it yet on a real Dreamcast, over a modem, at racing
speed, in a bigger race or on the live server. If you do, open an issue and
say how it went.

## What it changes

Two bytes of code, and the checksums of the disc sector they are in:

| Address | Change |
| --- | --- |
| `8C0DFDEC` | the delay is measured from the newest update, not the oldest |
| `8C0DFD8C` | an update stamped slightly ahead of your own clock no longer counts as hours old |

## Credit

Shuouma wrote the server that brought the game back online, and hosts it.

The patch and these pages were made with the help of an LLM.
