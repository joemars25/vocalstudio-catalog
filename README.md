# Vocal Studio music catalogue

This is the public list of pieces that the Vocal Studio app offers in Music Search. The app reads `vocalstudio-catalog.json` from this repository. It keeps a copy for offline use.

The repository contains **only** the catalogue: titles, composers, licences and links to the music files where their publishers host them. It contains no app source code, no user data and no music files.

## Licences

Every entry links to a file that its publisher released under an open licence. The licence is stated in each entry.

- **OpenScore Lieder:** voice-and-piano songs in MusicXML. They are released under [CC0](https://github.com/OpenScore/Lieder/blob/main/LICENSE.txt). The files are hosted on GitHub by OpenScore.
- **Mutopia Project:** MIDI files. They are in the public domain or under Creative Commons Attribution (CC BY) or Attribution-ShareAlike (CC BY-SA). The licence and source are given for each piece. The files are hosted at mutopiaproject.org.
  - For CC BY and CC BY-SA pieces, credit goes to the Mutopia Project and the typesetter named on each piece's Mutopia page.

The app refuses any entry whose licence does not allow free use: no "all rights reserved" and no non-commercial-only licences. Every file address must be https.

## Editing

Edit the list with the Vocal Studio catalogue admin page, copy the JSON, and replace `vocalstudio-catalog.json` here. The app checks every entry before it uses a new copy. If anything is wrong, it keeps the previous one.
