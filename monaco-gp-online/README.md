# Racing Simulation 2: Monaco Grand Prix Online

## latency.xdelta

Online, the other cars show up almost a second late, even on a perfect connection. The cause is in the
game, not the server.

The game draws the other cars slightly in the past on purpose, so that they move smoothly. To decide how
far back, it looks at the last five position updates, but checks the oldest one instead of the newest. So
it takes the connection for much slower than it is. The patch makes it check the newest.

| | Original | Patched |
| --- | --- | --- |
| Two Flycast clients on a local network, measured | about 0.8 s | about 0.15 s |
| 150 ms connection, calculated | about 0.95 s | about 0.3 s |

It works for whoever has it, also when the others in the race do not. It sends nothing different, so it
should work with the live server as it is.

**Tested** with two players in Flycast, at low speed, on a local server. **Not tested** on a real
Dreamcast, over a real modem, at racing speed, with more than two players or on the live server.

For this `track21.bin`, from a GDI with 2352-byte sectors:

| | SHA-1 |
| --- | --- |
| Original | `1716d5baa19cf7188c827e1848de3af38d49a271` |
| Patched | `76ab7ed1c3435de62e0ecd28ff6232518966cb2b` |

```
xdelta3 -d -s track21.bin latency.xdelta patched.bin
```

The full steps are in the [main README](../README.md). Two bytes of the game change, at `8C0DFDEC` and
`8C0DFD8C` in memory, plus the checksums of the disc sector they are in.

The game can be played online again thanks to Shuouma, who wrote the server and hosts it.

The patch and this text were made with the help of an LLM.
