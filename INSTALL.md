# Installing the Purumui Purumui English translation (v1.0.1)

The download contains only the changes to the game's disc image, not the game. You need your
own disc image of Purumui Purumui (Japan), the Redump version.

## What you need

- The [Redump](http://redump.org/disc/14821/) version of **Purumui Purumui (Japan)** (product code SLPS-02163): one `.cue`
  and one `.bin`. The disc has a single data track.
- The file that gets patched must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Purumui Purumui (Japan).bin` | 602,888,160 bytes | `83aded18f88fe743b20dc58ce6f7cdb99d53c3f0` |

  With any other file the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web
  browser also applies `.xdelta` files. The download does not include a patching program.
- A PlayStation emulator. Tested in DuckStation and PCSX-Redux. Not tested on real hardware.

## What is in the zip

| File | What it is |
|---|---|
| `PurumuiPurumui-EN-v1.0.1.xdelta` | The patch |
| `Purumui Purumui (English).cue` | Optional cue sheet, only for the side-by-side alternative below. Most people do not need it |
| `README.txt` | The release notes |

## How to apply

Patch the `.bin` with the `.xdelta`. Keep the file name, and open your usual `.cue`. That is all.

### With Delta Patcher

1. Original file = your `Purumui Purumui (Japan).bin`
2. XDelta patch = `PurumuiPurumui-EN-v1.0.1.xdelta`
3. Tick Backup original file in the settings, then Apply patch.

### With the command line

xdelta3 writes a new file, so rename the original first:

```
ren "Purumui Purumui (Japan).bin" "original.bin"
xdelta3 -d -s "original.bin" PurumuiPurumui-EN-v1.0.1.xdelta "Purumui Purumui (Japan).bin"
```

### Check the result

The patched file is 602,888,160 bytes with this SHA-1 checksum:

| File | SHA-1 after patching |
|---|---|
| Patched `.bin` | `289f6e21a26068a8efa973425912e79efc0dadfb` |

## Alternative: keep the Japanese and English discs side by side

Leave your file alone, save the patched file as `Purumui Purumui (English).bin` in the same
folder, and open `Purumui Purumui (English).cue` from the zip.

## After patching

Start a new game, or load an in-game save from your memory card. A save state made on the
Japanese game keeps the old program and text in memory, so load the game normally instead.

Controls: Circle confirms and talks, Cross cancels, Start opens the status screen, R1 opens
Check Ingredients in the cooking screens. In dungeons Circle attacks (hold it to charge),
Triangle changes medal and R1 merges or summons.
