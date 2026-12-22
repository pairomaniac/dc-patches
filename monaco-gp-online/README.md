# Racing Simulation 2: Monaco Grand Prix Online

**monaco-delayfix** fixes the lag that makes other cars show up almost
a second behind where they really are.

The bug is in the game and not the server. The game shows other cars slightly
in the past on purpose because that keeps their movement smooth. It decides
how far back to go by checking how old the last five updates are. The mistake
is that it checks the oldest one instead of the newest. That makes it think
your connection is much slower than it is.

| | Before | After |
| --- | --- | --- |
| Two Flycast players on a local network (measured) | 0.8 s | 0.15 s |
| Connection with a 150 ms delay (calculated) | 0.95 s | 0.3 s |

You only need to patch your own disc. It works even if nobody else in the race
has it but only you will see the difference. The game still sends the same
data as before so it should work with the live server.

## Which dump you need

The TOSEC one:

```
Racing Simulation 2 - Monaco Grand Prix On-Line v1.002 (2001)(Swing! - Ubi Soft)(PAL)[!]
```

Other GDI dumps work too if `track21.bin` is the same file. The patched one is
what the xdelta gives:

| | SHA-1 |
| --- | --- |
| Original | `1716d5baa19cf7188c827e1848de3af38d49a271` |
| Patched | `76ab7ed1c3435de62e0ecd28ff6232518966cb2b` |

The `.dcp` rebuilds the disc so its tracks have other checksums. The files on
it are the same as with the xdelta.

### The CDI

`monaco-delayfix-cdi.xdelta` is for this CDI and no other:

| | SHA-1 |
| --- | --- |
| Original | `35267e2785c9f0e768dd3451e15b3834fc5b049d` |
| Patched | `e8b35d1688a87f3b2d039de56697263ab6fd21a6` |

See [Applying a patch](../README.md#applying-a-patch) for the steps.

## Testing so far

Only two players on Flycast with a local server and slow driving near the
grid. The `.dcp` and the xdelta were tested that way from a GDI and the CDI
with its own xdelta. It hasn't been tried on a real Dreamcast or over a modem
yet. Racing at full speed and bigger lobbies are untested too. If you try it,
please open an issue and tell me how it went.

## Technical details

The patch changes two bytes of code and the checksums of their disc sector.

| Address | Change |
| --- | --- |
| `8C0DFDEC` | Measures the delay from the newest update instead of the oldest |
| `8C0DFD8C` | Stops an update stamped slightly ahead of your clock from counting as hours old |

## Credit

Shuouma wrote the server that brought the game back online and still hosts it.

The patch and these pages were made with the help of an LLM.
