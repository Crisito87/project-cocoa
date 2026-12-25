# Frequently asked questions

**What is Purikura?**
Purikura (プリクラ, from "print club") are small photo stickers printed by Japanese photo booths. The word is central to the game, so the translation keeps it. Photo booths themselves are called photo booths.

**Which disc do I need?**
The Japanese PlayStation disc **SLPS-01692**, dumped as one raw MODE2/2352 BIN with a CUE. Check your BIN against the hash in the [installation guide](INSTALL.md) before patching.

**Can I patch a CHD, ISO or a game with several files?**
No. Extract a CHD to BIN and CUE first, for example with `chdman extractcd`. The patch only accepts the exact Japanese BIN listed in the guide.

**Why does my patcher reject the file?**
The BIN does not match the supported dump. It may be a different dump, an already modified file or a CUE. Compare its SHA-256 with the guide.

**Which emulators work?**
Testing used PCSX-ReARMed and DuckStation. Other accurate PlayStation emulators are expected to work but were not tested. Use your own BIOS files.

**Does it work on a real PlayStation?**
It has not been tested on physical hardware. The patched disc keeps the original single-track layout, but console, modchip, optical drive emulator and CRT behaviour remain unverified.

**Do my Japanese saves work?**
Yes. In emulator tests the English version loaded saves made by the Japanese game. Earlier tests also loaded English saves in the Japanese game. The save title on the memory card is now in English. Back up your memory card before switching versions.

**Is the PocketStation program translated?**
Yes. Its menus, fortunes and results are in English. It was tested in an emulation harness only, not on a real PocketStation. Profile names are limited to four characters.

**Are the voices dubbed?**
No. The original Japanese voices and music are unchanged. English captions are drawn over the films while they play.

**Why are some names in the staff roll still in Japanese?**
The translation gives English readings only for names that could be confirmed from earlier credits or public sources. Ten names keep their original Japanese spelling rather than a guessed reading.

**Why is some Japanese lettering still visible?**
Some photo frames show Japanese cultural objects, such as a karuta card, a Shichi-Go-San sign and a lion-dance call. These are part of the artwork and are kept on purpose. Signs painted inside the films are also unchanged. Their meaning is captioned where it matters.

**How do I report a problem?**
Open a [bug report](https://github.com/Crisito87/project-cocoa/issues) and include the English BIN hash, your emulator or hardware, the area and stage, and the steps to reproduce the problem. Do not attach game images, BIOS files or saves.
