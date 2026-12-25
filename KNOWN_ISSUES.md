# Compatibility and known issues

These notes apply to English 1.0 (English BIN SHA-256 `13739f7c79d6eb4676b42fbebbbe95889f17d29e0afbd0bbf8e30fb66a9f1fd9`).

## Testing coverage

- Testing used the PCSX-ReARMed and DuckStation emulators. Physical PlayStation consoles, modchips, optical drive emulators and CRT televisions remain unverified.
- The PocketStation program was tested in an emulation harness only. Running it on a real PocketStation remains unverified.
- An uninterrupted recorded session reaches Area 1 Stage 2, a photo booth and loading a save. Later areas, bonus stages and both endings were checked with controlled emulator tests that used saved checkpoints or memory edits. An unassisted playthrough to both endings has not been documented.
- Every message and caption was displayed in the game's renderer, many of them through controlled tests. Thirteen messages stored on the disc have no known trigger in the game.
- Real faulty memory cards were not used. The card error messages were checked by forcing each error in the emulator.
- RetroAchievements and multitap play were not tested.

## Translation notes

- Four film lines are best readings of unclear Japanese speech: one exchange in each of the Area 2, Area 3 and Area 4 films, and a short call in the first ending. Each fits the scene, but the exact words are uncertain.
- A sign in Area 3 asks a money quiz and says another character in the area will give the answer. No message in the game was found to answer it, so the quiz is translated as it stands.
- One message in Area 1 is signed "Hiropon". It is probably a staff nickname and is kept as written.
- Ten names in the staff roll keep their Japanese spelling, because their readings could not be confirmed.
- Lettering that is part of the artwork on some photo frames, such as a karuta card, a Shichi-Go-San sign and a lion-dance call, is kept in Japanese on purpose. Signs painted inside the films are unchanged.
- Some system messages are short because of space, for example "Data exists." Two messages lack part of the original red emphasis.
- PocketStation profile names are limited to four characters.

## Display

- An item picture inside a message is followed by a small gap before "?" or "!". The gap is built into the original pictures. Japanese always follows them with a particle, so the gap was not visible there.
- On the album's AREA 2 to AREA 5 labels, a one-pixel dot sits before the number, and the number stands two pixels taller than the word AREA. The Hidden label sits slightly low. All remain legible.
- Five film captions extend a few pixels beyond the usual safe area at the sides, and most caption lines sit near the bottom of the screen. A CRT television with heavy overscan may crop their edges.
- Some Japanese pictures remain in the game data with no known visible use, such as unused memory card warnings and scoring labels.

## Inherited from the original game

- The stage-clear picture is partly black, and a blue strip appears near CLEAR!.
- After START there is a long "Please wait..." while the game checks the memory card.
- Some "!" signs show no text.
- The album screen shifts sideways slightly between frames.
- The photo booth's pose page does not name the button that takes the picture.

[Report a bug](https://github.com/Crisito87/project-cocoa/issues)
