# Twiglot lessons

Lesson packs for Twiglot, a language app that teaches how a language works: its word order, its endings, its writing, and how people really say things.

| Pack | Language | Lessons |
|---|---|---|
| `zh-foundations` | Mandarin | 1 |
| `es-foundations` | Spanish | 1 |
| `fr-foundations` | French | 1 |

`index.json` lists every pack with its version and the size and SHA-256 of each file. The app reads it to find newer lessons, and checks each file against it before using it. `FORMAT.md` describes what a pack holds.

## How far the lessons have been checked

Each lesson's `checked` field in `pack.json` says what it was compared against. So far that is a grammar checker, verb tables, a dictionary and open reference grammars. No fluent speaker has read the lessons yet, and the Casual parts (slang and online writing) have had no outside check at all. Corrections are welcome.

## License

The lesson content is licensed under [Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/) (see `LICENSE`). You may reuse and adapt it with credit, under the same license.
