# Kyoro-chan's Purikura Mission — English Translation v1.0

[Download the patch ZIP](https://github.com/Crisito87/project-cocoa/releases/download/v1.0/Project_Cocoa_English_1.0.zip) · [Release page](https://github.com/Crisito87/project-cocoa/releases/tag/v1.0) · [Install](INSTALL.md)

English 1.0 is the first public English translation of *Kyoro-chan no Purikura Daisakusen* from Project Cocoa. It covers the in-game messages, film captions, interface graphics, lettered photo frames, staff roll and PocketStation program. The [changelog](CHANGELOG.md) lists the contents.

## Translation coverage

| Content | English 1.0 |
|---|---|
| In-game messages | 204 of 204, each checked by its identifier in the patched game |
| Film captions | 81 captions in 14 films, including 13 staff-roll entries |
| Interface graphics | Title, menus, Options, pause, album, stage clear, area and bonus banners, minigames |
| Photo frames | 9 lettered frames, with matching album thumbnails |
| Staff roll | Every role, and 13 of 23 name entries with documented readings |
| PocketStation | Menus, fortunes, readings and results |

The captions are drawn over the original films while they play, and follow the original speech timing. The original video and audio files are unchanged.

Japanese that remains on purpose: ten staff names, cultural lettering on some photo frames, scenery signs inside the films and the Japanese voices, which are captioned.

## Verification

- Floating IPS applied the packaged BPS to the supported Japanese BIN and reproduced the approved English BIN byte for byte. A second, separately written BPS applier gave the same result.
- An independent reader, separate from the build tools, matched all 204 installed messages to the translation catalog by identifier and found no leftover Japanese text. It also matched all 81 installed captions, with their start and end times, to the caption script.
- All 425 changed sectors carry valid error-correction data. All 27 audio and video files match the original disc. The image keeps the original single-track layout and size.
- Earlier runtime checks displayed every message and caption in the game. Many used saved checkpoints, memory edits or forced triggers. Those results apply to text that is unchanged in English 1.0. Checks on English 1.0 itself focused on the redrawn interface lettering.
- An uninterrupted 19-minute PCSX-ReARMed session from power-on used scripted controller input, with no save states, memory edits or level skips. It covered the opening film, Options and Sound Test, all three minigames, saving, Stage 1 and its clear, a Stage 2 photo booth, the album and loading a save. DuckStation booted the English 1.0 image and played the opening film.
- Japanese saves loaded in the English version during emulator testing.
- Human playtesting and final release acceptance were completed.

The film dialogue was transcribed with speech-recognition models. The readings were checked against the audio, the action on screen and the surrounding lines. AI-assisted linguistic review compared the translation with the original Japanese. Independent human Japanese-language review remains outstanding. See [compatibility and known issues](KNOWN_ISSUES.md) for the limits of emulator, hardware and language coverage.

## Verification hashes

| File | SHA-256 |
|---|---|
| BPS patch | `655693c7d73bced9fccd268e12a4ded3ab373b281cbb3c1115fb50969943fbfe` |
| Japanese BIN · SLPS-01692 | `a0760eb9d4637a69664162bc7861af77e302f68858976f555f6c71005ba4ea77` |
| English 1.0 BIN | `13739f7c79d6eb4676b42fbebbbe95889f17d29e0afbd0bbf8e30fb66a9f1fd9` |

The release page lists the SHA-256 of the ZIP. [Installation and additional checksums](INSTALL.md) · [Credits and AI assistance](CREDITS.md)
