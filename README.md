# dc-patches

Small fixes for Dreamcast games, as xdelta patches. Bring your own dump of
the game; the patches only hold what changes.

| Game | Patch | What you get |
| --- | --- | --- |
| *Racing Simulation 2: Monaco Grand Prix Online* | [monaco-delayfix](monaco-gp-online/) | The other cars online are no longer almost a second behind |

## Applying a patch

You need [xdelta3](https://github.com/jmacd/xdelta) and the game as a GDI:
a folder with a `.gdi` and its track files. CDI and CHD images won't work.

1. **Copy the game's folder** and work in the copy, so the original stays
   as it is.
2. **Check your dump.** Each patch is made for one track file, and its page
   gives that file's SHA-1. To see yours, with `track21.bin` as the example:

   | System | Command |
   | --- | --- |
   | Windows | `certutil -hashfile track21.bin SHA1` |
   | macOS | `shasum track21.bin` |
   | Linux | `sha1sum track21.bin` |

   If it differs, you have another dump and the patch won't apply.
3. **Apply it**, with the patch in the same folder:

   ```
   xdelta3 -d -s track21.bin monaco-delayfix.xdelta patched.bin
   ```
4. **Swap the file.** Delete `track21.bin` from the copy and rename
   `patched.bin` to `track21.bin`. The `.gdi` needs no changes.

In an emulator, boot the patched game from the start. A savestate from the
original brings the old code back with it.
