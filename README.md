# dc-patches

Patches for Dreamcast games, as xdelta files. They hold only the changes, so you need your own dump of
the game.

| Game | Patch | What it does |
| --- | --- | --- |
| Racing Simulation 2: Monaco Grand Prix Online | [latency](monaco-gp-online/) | Other cars online show up much less late |

## Applying a patch

Each patch is for one track of a GDI dump, and only for the exact file whose SHA-1 is given on its page.
You need [xdelta3](https://github.com/jmacd/xdelta).

1. Make a copy of the game's folder and work in that.
2. Check the track's SHA-1: `sha1sum track21.bin` on Linux, `shasum track21.bin` on macOS,
   `certutil -hashfile track21.bin SHA1` on Windows.
3. Apply the patch: `xdelta3 -d -s track21.bin patch.xdelta patched.bin`
4. Delete the old track in the copy and give `patched.bin` its name. The `.gdi` stays as it is.

If xdelta3 reports a checksum mismatch, your dump is a different one and the patch is not for it. CDI and
CHD images do not work.

In an emulator, start the patched game from boot. A savestate made with the original game still has the
old code in it.
