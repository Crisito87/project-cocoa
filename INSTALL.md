# Installing Kyoro-chan's Purikura Mission English 1.0

## What you need

- Your own Japanese *Kyoro-chan no Purikura Daisakusen* disc, **SLPS-01692**, PlayStation, NTSC-J, published by Tomy in 1999. The supported dump matches the Redump entry *Kyoro-chan no Prikura Daisakusen (Japan)*. Match the raw track hash below. Other dumps and reissues are unverified.
- One raw BIN with its CUE. Track 01 is MODE2/2352, 148,550 sectors, INDEX 01 at 00:00:00. The Japanese and English BINs are both **349,389,600 bytes**.

## Quick installation

[**BPS (ZIP)**](https://github.com/Crisito87/project-cocoa/releases/download/v1.0/Project_Cocoa_English_1.0.zip) · [**xdelta3/VCDIFF**](https://github.com/Crisito87/project-cocoa/releases/download/v1.0/Project_Cocoa_English_1.0.xdelta) · [SHA-256](https://github.com/Crisito87/project-cocoa/releases/download/v1.0/Project_Cocoa_English_1.0_SHA256SUMS.txt)

Choose **one** patch. Both produce the same complete image, byte for byte. Both include the English movie captions.

1. Back up your saves. Locate the original Japanese BIN (Track 01). Use a **copy** of that file for patching. Keep the original safe.
2. Create an empty folder for the translation. Copy the CUE into it without renaming anything.
3. Check the original file and download against the SHA-256 values below. For example, on Windows with 7-Zip installed, right-click the file and choose **7-Zip → CRC SHA → SHA-256**. Stop if a value differs and check the edition.

### Option 1 · BPS with Floating IPS

Download and extract the ZIP. Open [Floating IPS](https://github.com/Sir-Walrus/Flips/releases/latest) and choose **Apply Patch**. Select `Project_Cocoa_English_1.0.bps`, then the copy of the Japanese BIN. Save the result in the translation folder under the original BIN filename.

### Option 2 · xdelta3 with Delta Patcher

Download `Project_Cocoa_English_1.0.xdelta`. In [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases/latest), select the copy of the Japanese BIN under **Original file** and the `.xdelta` under **XDelta patch**. Enable **Backup original file** and keep **Checksum validation** on. Click **Apply patch**. Move the BIN with `PATCHED` in its name to the translation folder and rename it to the original BIN filename.

### Final check

Verify the translated BIN's SHA-256, then open the **CUE** in the translation folder. Keeping the original filenames lets you use the CUE without editing it.

| File | SHA-256 |
|---|---|
| The original Japanese BIN (Track 01) | `a0760eb9d4637a69664162bc7861af77e302f68858976f555f6c71005ba4ea77` |
| ZIP | `45be352ff6a9e433943a6e85d030ce8eebc8bf14b9be8da2414b201721c8eaed` |
| BPS | `655693c7d73bced9fccd268e12a4ded3ab373b281cbb3c1115fb50969943fbfe` |
| xdelta3 | `e3015d2f49aa627358fd1aa210db4d93185dc695c9d3a7d2ffb795ea554f8fc6` |
| Translated BIN | `13739f7c79d6eb4676b42fbebbbe95889f17d29e0afbd0bbf8e30fb66a9f1fd9` |

## Check the files

Hash the raw BIN, not its CUE. Renaming the file does not change its checksum. Keep your original files and saves backed up.

| File | SHA-256 |
|---|---|
| Japanese BIN | `a0760eb9d4637a69664162bc7861af77e302f68858976f555f6c71005ba4ea77` |
| Project_Cocoa_English_1.0.bps | `655693c7d73bced9fccd268e12a4ded3ab373b281cbb3c1115fb50969943fbfe` |
| English 1.0 BIN | `13739f7c79d6eb4676b42fbebbbe95889f17d29e0afbd0bbf8e30fb66a9f1fd9` |

| BIN | CRC32 | SHA-1 | MD5 |
|---|---|---|---|
| Japanese | `46b55ee7` | `458deec60afb6101fb95ed392b59bb9041c74e00` | `39711eacc3651aaa96d0f22d08d9b45f` |
| English 1.0 | `a1831a96` | `202b6fe3c6f17d53d353277e37a6606259382375` | `8101f94ad23d6cdf89ea732d06beb40c` |

For an optional command-line SHA-256 check, use the command for your system with your own file name.

- Windows PowerShell — `Get-FileHash -Algorithm SHA256 "Kyoro-chan no Prikura Daisakusen (Japan).bin"`
- macOS — `shasum -a 256 "Kyoro-chan no Prikura Daisakusen (Japan).bin"`
- Linux — `sha256sum "Kyoro-chan no Prikura Daisakusen (Japan).bin"`

## Optional BPS walkthrough with a renamed output

1. Start from a clean Japanese image. If you have a CHD, first extract the BIN and CUE with a CD-aware tool such as `chdman extractcd`, then verify the BIN. Never apply the patch to a CHD, a CUE, an ISO or an already patched file.
2. In Flips, choose **Apply Patch**. Select `Project_Cocoa_English_1.0.bps`, then the verified Japanese BIN. Save the result as a new file, for example `Kyoro-chan's Purikura Mission (English 1.0).bin`. If the patcher rejects the source file, stop and check the dump.
3. Compare the new BIN's size and SHA-256 with the table. If they differ, the file is not the English 1.0 image.
4. Copy your CUE, give it the same name as the English BIN (ending in `.cue`) and keep it in the same folder. In the copy, change only the quoted file name on the FILE line. For the supported layout the CUE reads as follows.

```text
FILE "Kyoro-chan's Purikura Mission (English 1.0).bin" BINARY
  TRACK 01 MODE2/2352
    INDEX 01 00:00:00
```

5. Open the English **CUE** in a PlayStation emulator, with your own BIOS files. Use NTSC timing and a 4:3 display. In menus ○ confirms and ✕ goes back. In the stages ✕ jumps.
6. Save with the in-game memory card prompts and wait for the confirmation before quitting. Prefer in-game saves to emulator save states when moving between versions.

The English title logo confirms that the patched disc is running. See the [FAQ](FAQ.md) and [known issues](KNOWN_ISSUES.md).
