# dc-patches

Small fixes for Dreamcast games as xdelta patches. You need your own dump of
the game.

| Game | Patch | What it fixes |
| --- | --- | --- |
| *Racing Simulation 2: Monaco Grand Prix Online* | [monaco-delayfix](monaco-gp-online/) | Other cars lagging almost a second behind online |

## Applying a patch

Get [xdelta3](https://github.com/jmacd/xdelta) and a GDI dump of the game.
CDI and CHD images won't work.

1. **Make a copy of the game's folder** and work in the copy.
2. **Check your dump.** Every patch is made for one track file and its page
   lists the SHA-1 that file should have. This shows yours:

   | System | Command |
   | --- | --- |
   | Windows | `certutil -hashfile track21.bin SHA1` |
   | macOS | `shasum track21.bin` |
   | Linux | `sha1sum track21.bin` |

   If it doesn't match you have a different dump and the patch won't work.
3. **Put the patch in the same folder and apply it:**

   ```
   xdelta3 -d -s track21.bin monaco-delayfix.xdelta patched.bin
   ```
4. **Delete the old `track21.bin`** and rename `patched.bin` to `track21.bin`.

That's it. The `.gdi` file stays the same.

If you play on an emulator, don't load a savestate you made before patching.
It still has the old code in it.
