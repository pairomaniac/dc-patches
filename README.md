# dc-patches

Small fixes for Dreamcast games as xdelta patches. You need your own dump of
the game.

| Game | Patch | What it fixes | |
| --- | --- | --- | --- |
| *Racing Simulation 2: Monaco Grand Prix Online* | [monaco-delayfix](monaco-gp-online/) | Other cars lagging almost a second behind online | [Download](https://github.com/pairomaniac/dc-patches/releases/download/monaco-delayfix-v1/monaco-delayfix.xdelta) |

## Applying a patch

You need a GDI dump of the game. CDI and CHD images won't work. This is the
right one by its TOSEC name:

- **Monaco:** `Racing Simulation 2 - Monaco Grand Prix On-Line v1.002 (2001)(Swing! - Ubi Soft)(PAL)[!]`

1. **Make a copy of the game's folder** and work in the copy.
2. **Open one of these patchers** in your browser:

   1. [xdelta-wasm](https://kotcrab.github.io/xdelta-wasm/)
   2. [Romhacking.net patcher](https://www.romhacking.net/patch/)
   3. [xDelta Patcher Online](https://xdeltapatcher.com/)
3. **Pick the two files.** The original file is the track named on the patch's
   page. For Monaco that is `track21.bin`. The patch is the `.xdelta` file.
4. **Apply the patch and save the result.**
5. **Replace the track in your copy.** Delete the old `track21.bin` and give
   the new file that name.

The `.gdi` file stays the same. If you play on an emulator, don't load a
savestate you made before patching. It still has the old code in it.

### If it gives a checksum error

You probably have a different dump. The patch's page lists the SHA-1 your
track should have. This shows yours:

| System | Command |
| --- | --- |
| Windows | `certutil -hashfile track21.bin SHA1` |
| macOS | `shasum track21.bin` |
| Linux | `sha1sum track21.bin` |

### From the command line

[xdelta3](https://github.com/jmacd/xdelta) does the same thing:

```
xdelta3 -d -s track21.bin monaco-delayfix.xdelta patched.bin
```
