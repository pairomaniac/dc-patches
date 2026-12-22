# dc-patches

Small fixes for Dreamcast games as DCP and xdelta patches. You need
your own dump of the game.

| Game | Patch | What it fixes | GDI | CDI |
| --- | --- | --- | --- | --- |
| *Racing Simulation 2: Monaco Grand Prix Online* | [monaco-delayfix](monaco-gp-online/) | Other cars lagging almost a second behind online | [DCP][monaco-dcp]<br>[xdelta][monaco-xdelta] | [xdelta][monaco-cdi] |

[monaco-dcp]: https://github.com/pairomaniac/dc-patches/releases/download/monaco-delayfix-v1/monaco-delayfix.dcp
[monaco-xdelta]: https://github.com/pairomaniac/dc-patches/releases/download/monaco-delayfix-v1/monaco-delayfix.xdelta
[monaco-cdi]: https://github.com/pairomaniac/dc-patches/releases/download/monaco-delayfix-v1/monaco-delayfix-cdi.xdelta

## Applying a patch

You need your own dump of the game. This is the right one by its TOSEC name:

- **Monaco:** `Racing Simulation 2 - Monaco Grand Prix On-Line v1.002 (2001)(Swing! - Ubi Soft)(PAL)[!]`

The patch comes in two forms and both make the same change. Use the `.dcp`
unless you prefer xdelta. If your copy is a CDI, go to [With a CDI](#with-a-cdi).

### With Universal Dreamcast Patcher

[Universal Dreamcast Patcher](https://github.com/DerekPascarella/UniversalDreamcastPatcher/releases/latest)
runs on Windows, macOS and Linux.

1. **Open the Apply Patch tab.**
2. **Pick your disc image** as the source and the `.dcp` file as the patch.
3. **Pick a folder for the result** and click Apply Patch.

You get a new patched disc image. Your original isn't changed.

This has been tested with a GDI. The patcher also takes CUE/BIN and CHD but
those are untested with this patch. CDI images won't work. See
[With a CDI](#with-a-cdi) for those.

**Make sure you have the right version of the game.** The patcher can't always
tell and may patch a different version without an error.

If you play on an emulator, don't load a savestate you made before patching.
It still has the old code in it.

### With xdelta

This needs a GDI dump. A CDI has [its own patch](#with-a-cdi).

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

The `.gdi` file stays the same. The warning about savestates above goes for
this too.

#### If it gives a checksum error

You probably have a different dump. The patch's page lists the SHA-1 your
track should have. This shows yours:

| System | Command |
| --- | --- |
| Windows | `certutil -hashfile track21.bin SHA1` |
| macOS | `shasum track21.bin` |
| Linux | `sha1sum track21.bin` |

#### From the command line

[xdelta3](https://github.com/jmacd/xdelta) does the same thing:

```
xdelta3 -d -s track21.bin monaco-delayfix.xdelta patched.bin
```

### With a CDI

A CDI is a single file and has an xdelta of its own. For Monaco that is
`monaco-delayfix-cdi.xdelta`. It only works with the CDI whose SHA-1 is on
[the patch's page](monaco-gp-online/#the-cdi).

1. **Open one of these patchers** in your browser:

   1. [xdelta-wasm](https://kotcrab.github.io/xdelta-wasm/)
   2. [Romhacking.net patcher](https://www.romhacking.net/patch/)
2. **Pick your `.cdi`** as the original file and the `.xdelta` as the patch.
3. **Apply the patch and save the result** as a new `.cdi`.

xDelta Patcher Online won't work here. It has a limit of 512 MiB and the CDI
is bigger than that.

The command line works too:

```
xdelta3 -d -s original.cdi monaco-delayfix-cdi.xdelta patched.cdi
```

The warning about savestates above goes for this too.
