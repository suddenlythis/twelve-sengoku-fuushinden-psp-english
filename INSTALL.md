# Installing Twelve - Warring States: Legend of the Sealed Gods, the English translation (v1.0)

The download contains only the changes to the game's files, not the game. You need your own copy of
**Twelve - Sengoku Houshinden (Japan)** (ULJM-05031), the Redump version.

## What you need

- The Japanese game as in the Redump version. The file that gets patched must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Twelve - Sengoku Fuushinden (Japan).iso` | 1,733,165,056 bytes | `0ce3a92dba5e49c35f46914d75ee2d46a1af1cd2` |

  Your file may have another name. What matters is the size and the checksum. With any other file
  the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web browser also applies `.xdelta` files. The download does not include a patching program.
- A PSP emulator such as PPSSPP, or a PSP with custom firmware that runs unencrypted EBOOTs.

## What is in the zip

| File | What it is |
|---|---|
| `TwelveSengokuHoushinden-EN-v1.0.xdelta` | The patch |
| `README.txt` | The release notes, with these steps |

## How to apply

### With Delta Patcher

1. Original file = your `Twelve - Sengoku Fuushinden (Japan).iso`
2. XDelta patch = `TwelveSengokuHoushinden-EN-v1.0.xdelta`
3. Tick "Backup original file" in the settings, then Apply patch.
4. Rename the patched file to `Twelve - Sengoku Houshinden (English).iso`.

### With the command line

```
xdelta3 -d -s "Twelve - Sengoku Fuushinden (Japan).iso" "TwelveSengokuHoushinden-EN-v1.0.xdelta" "Twelve - Sengoku Houshinden (English).iso"
```

To check the result, the patched file must be:

| File | Size | SHA-1 |
|---|---|---|
| `Twelve - Sengoku Houshinden (English).iso` | 1,733,271,552 bytes | `6eeecae2faf88d1d07ea8744fcac928033041412` |

## After patching

- A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Saves on the memory stick work.

## Problems

- "The patch does not apply" or a checksum error: your file is not the Redump version, or it was already
  patched. Start again from an untouched copy.
- The game shows Japanese text after loading a save state: the state was made with the Japanese game.
  Boot the game fresh.

If something else goes wrong, open an issue on the project page and say which file you patched and what
happened.
