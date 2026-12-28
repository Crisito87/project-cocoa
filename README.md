# Project Cocoa — Kyoro-chan's Purikura Mission

*Kyoro-chan no Purikura Daisakusen* (キョロちゃんのプリクラ大作戦) · PlayStation · Japan · 1999

Kyoro-chan, the bird mascot of Morinaga's ChocoBall chocolates, sets out to find the legendary golden Purikura. Purikura are the photo stickers printed by Japanese photo booths. Across five areas of side-scrolling platform stages, Kyoro-chan jumps, headbutts and butt-slams through enemies, then finds the hidden photo booths and poses for pictures. Each photo fills a space in the album, and rare frames reward players who discover their secret conditions. The disc also has three minigames and a PocketStation fortune-telling program.

Project Cocoa English 1.0 is a free English translation for the Japanese PlayStation disc **SLPS-01692**.

[**BPS (ZIP)**](https://github.com/Crisito87/project-cocoa/releases/download/v1.0/Project_Cocoa_English_1.0.zip) · [**xdelta3/VCDIFF**](https://github.com/Crisito87/project-cocoa/releases/download/v1.0/Project_Cocoa_English_1.0.xdelta) · [SHA-256](https://github.com/Crisito87/project-cocoa/releases/download/v1.0/Project_Cocoa_English_1.0_SHA256SUMS.txt) · [Installation guide](INSTALL.md) · [FAQ](FAQ.md) · [Known issues](KNOWN_ISSUES.md) · [Report a bug](https://github.com/Crisito87/project-cocoa/issues)

Choose **one** patch. Both produce the same complete image, byte for byte. Both include the English movie captions.

## Screenshots

These are English 1.0 captures from one continuous emulator session, at twice the native 320 × 240 resolution.

<table>
<tr>
<td width="50%" align="center"><img src="screenshots/title.png" alt="English title logo Kyoro-chan's Purikura Mission with a Press START prompt" width="100%"><br><sub>Title screen</sub></td>
<td width="50%" align="center"><img src="screenshots/opening-film.png" alt="Opening film with the caption: What? STILL taking photos? Give me a break." width="100%"><br><sub>Opening film with English captions</sub></td>
</tr>
<tr>
<td align="center"><img src="screenshots/stage-sign.png" alt="A Stage 1 sign explains that holding the jump button makes Kyoro-chan jump higher and farther" width="100%"><br><sub>Tutorial signs in the stages</sub></td>
<td align="center"><img src="screenshots/photo-booth.png" alt="Kyoro-chan inside a photo booth, with instructions for setting the pose and taking the picture" width="100%"><br><sub>Posing in a photo booth</sub></td>
</tr>
<tr>
<td align="center"><img src="screenshots/stage-clear.png" alt="Album page with CLEAR!, Remaining Purikura 20 and Stage 1" width="100%"><br><sub>Stage clear</sub></td>
<td align="center"><img src="screenshots/album.png" alt="The album page for Area 1 with Continue, Title and Album options" width="100%"><br><sub>Album and continue menu</sub></td>
</tr>
<tr>
<td align="center"><img src="screenshots/options.png" alt="Options and Sound Test screen with SOUND, BGM, SFX, MEMORY CARD and MINI GAME settings" width="100%"><br><sub>Options and Sound Test</sub></td>
<td align="center"><img src="screenshots/minigame-menu.png" alt="Minigame menu with Start, a player count, Quit and advice about saving the high score" width="100%"><br><sub>Minigame menu</sub></td>
</tr>
</table>

## Gameplay video

[Watch the English 1.0 gameplay video](https://youtu.be/6EHGL7Nrwgg) · The recording shows English 1.0 in one continuous PCSX-ReARMed session from power-on, with the original game audio. The controller inputs were scripted in advance, so the play is not live. No save states, memory edits or level skips were used. It covers the opening film, Options, all three minigames, saving, Area 1 Stages 1 and 2, a photo booth, the album and continuing from a save.

## Translation features and coverage

- English text for all 204 in-game messages: signs, tutorials, character dialogue, hints and memory card messages.
- English captions in 14 films, 81 in all, including the opening, the five area scenes, the endings and the staff roll. The captions are drawn over the original films while they play.
- English title logo, menus, Options, pause, album, stage clear, area banners and minigame screens, lettered with pixel fonts drawn for this translation.
- English lettering on nine photo frames, with album thumbnails to match.
- English staff-roll roles, and 13 staff names whose readings are documented.
- The PocketStation program and the memory card save title are in English.

### Status at a glance

| Area | English 1.0 |
| --- | --- |
| Translated content | All 204 messages, interface graphics, nine lettered photo frames, staff-roll roles and the PocketStation program |
| Cinematic localization | 81 English captions in 14 films. The original video and audio are unchanged |
| Intentionally untranslated | Ten staff names with undocumented readings, cultural lettering on some photo frames, scenery signs inside the films, and the Japanese voices, which are captioned |
| Original assets preserved | All 27 audio and video files match the original disc. Music, timing, gameplay, progression and save format are unchanged |
| Code changes | Text pointers, one menu layout table and a routine that draws the film captions. The game rules are unchanged |
| Testing | Human playtesting and final release acceptance were completed. Emulator testing used PCSX-ReARMed and DuckStation |
| Untested | Physical PlayStation consoles, a real PocketStation, CRT televisions, RetroAchievements and an unassisted playthrough to both endings |
| Known limitations | Four uncertain film lines, two unresolved references, minor lettering details and inherited quirks. [Known issues](KNOWN_ISSUES.md) |

## Installation requirements

Use the original Japanese PlayStation edition of *Kyoro-chan no Purikura Daisakusen* (**SLPS-01692**, NTSC-J). The supported dump matches the Redump entry *Kyoro-chan no Prikura Daisakusen (Japan)*. It is one raw **MODE2/2352** track of 148,550 sectors, in a 349,389,600-byte BIN with a matching CUE.

1. Back up your original files and saves. Choose the BPS inside the ZIP or the separate xdelta.
2. Use Floating IPS for BPS or Delta Patcher for xdelta. Apply your patch once to a copy of the Japanese BIN and keep the output in a new folder.
3. Check the English BIN's hash. Copy the CUE, change the file name inside it to the English BIN and open the copy in a PlayStation emulator.

[Complete installation guide and sample CUE](INSTALL.md)

### Verification hashes

| File | SHA-256 |
|---|---|
| Release ZIP | `45be352ff6a9e433943a6e85d030ce8eebc8bf14b9be8da2414b201721c8eaed` |
| BPS patch | `655693c7d73bced9fccd268e12a4ded3ab373b281cbb3c1115fb50969943fbfe` |
| Japanese BIN · SLPS-01692 | `a0760eb9d4637a69664162bc7861af77e302f68858976f555f6c71005ba4ea77` |
| English 1.0 BIN | `13739f7c79d6eb4676b42fbebbbe95889f17d29e0afbd0bbf8e30fb66a9f1fd9` |

## Compatibility and testing

Human playtesting and final release acceptance were completed. In PCSX-ReARMed, an uninterrupted 19-minute session from power-on used scripted controller input, with no save states or memory edits. It covered the opening film, Options, all three minigames, saving, Stage 1 and its clear, a Stage 2 photo booth, the album and loading a save. Controlled emulator tests used saved checkpoints or memory edits to reach later areas, bonus stages, the endings, all 81 captions and the rarer messages. DuckStation booted the English 1.0 image and played its opening film.

Applying the packaged patch to the supported Japanese BIN with Floating IPS reproduces the approved English BIN byte for byte. An independent reader matched all 204 installed messages and all 81 captions to the translation catalog.

[Verification and release notes](RELEASE_NOTES.md)

## Known limitations

Physical PlayStation hardware, a real PocketStation and CRT televisions remain unverified. Four film lines are best readings of unclear speech. The answer to one quiz and the identity of one signature remain unresolved. A few lettering details and inherited quirks of the original remain, and captions near the screen edge may be cropped by heavy CRT overscan.

[Compatibility and known issues](KNOWN_ISSUES.md)

## Credits and AI assistance

- **Cris — Project Lead & Localization Director**
- **Íris (ChatGPT / OpenAI) — Project Planning, Localization Strategy & QA Coordination**
- **AI-assisted contributors — Translation, Reverse Engineering, Implementation, Graphical Localization & Automated QA:** Claude (Anthropic)

### AI assistance

This project was developed using extensive AI assistance for translation, reverse engineering, programming, graphical localization and automated testing under human direction. Claude (Anthropic) translated the Japanese text, reverse-engineered the game's text and film systems, wrote the build and test tools, drew the English lettering and ran the emulator tests. Speech-recognition models transcribed the film dialogue, and the readings were checked against the audio and the action on screen.

AI-assisted linguistic review compared the translation with the original Japanese. Independent human Japanese-language review remains outstanding.

[Full credits](CREDITS.md) · [Licenses](LICENSES.md) · [Third-party notices](THIRD_PARTY_NOTICES.md)

## Bug reporting and official links

[Report a bug](https://github.com/Crisito87/project-cocoa/issues) · [English 1.0 release](https://github.com/Crisito87/project-cocoa/releases/tag/v1.0) · [All releases](https://github.com/Crisito87/project-cocoa/releases)

Use the **Bug report** template. Include the patch version, the English BIN hash, your emulator or hardware, the area and stage, and the steps to reproduce the problem. A screenshot helps. Keep game images, BIOS files, saves and personal information private.

## Rights and distribution

Project Cocoa is an unofficial, non-commercial fan translation. The free ZIP contains one BPS patch and documentation. Players must supply their own copy of the original game. *Kyoro-chan no Purikura Daisakusen*, Kyoro-chan and the original assets belong to their respective rights holders. Tomy, Morinaga, Sony and the AI providers do not sponsor or endorse this project.
