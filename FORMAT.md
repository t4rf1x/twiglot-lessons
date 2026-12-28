# Twiglot lesson packs, format 1

A pack is a folder: `pack.json`, one JSON file per lesson, and later its audio. It holds everything a lesson says. The app and the web pages (`../lesson.html?lesson=es-1`) hold none of it, and no rule of any language.

`python3 app-release/language_packs.py check` says what is wrong with the packs, and `index` rewrites `index.json` and raises the version of a changed pack. The tests run `check`, so a broken pack cannot go live or be published. Then open `../check.html`, which takes every test the way a learner would.

## The rules that protect a learner's progress

- A lesson's `id` (`zh-1`), a test part's `key` and a question's `id` never change and are never used again for something else. Progress is kept under them.
- Fixing a sentence keeps its question's id. A question that asks something new gets a new id.
- Adding a question or a part takes nothing away: what was passed stays passed.
- `format` goes up only when an older app would misread the file. An app ignores fields it doesn't know and leaves alone a pack with a higher format.

## index.json

Written by the script: each pack's id, language, name, version, path, and the size and SHA-256 of `pack.json` and of every lesson file.

## languages/

One file per language, `languages/es.json`, `languages/fr.json`, `languages/de.json` and `languages/pt.json`, made by `python3 app-release/language_data.py build es fr de pt` from English Wiktionary through the kaikki.org extract (CC BY-SA 4.0). It holds what is true of the language whatever the lesson: for each word a pack uses, by part of speech, its `glosses`, a verb's `present` forms by person (`1SG` to `3PL`), a noun's `gender` and `plural`. Two things in it are written by hand: `subjects`, which person each subject word is, and `you`, the persons English "you" can stand for. `absent` lists the words with no entry.

`check` reads it: every verb form a lesson lists must be a present form there, and wherever a sentence says who does it, in its own subject or in its English, the ending must fit. The subject is read from slot `s`, or from a slot `m` when something else stands first, as in German. Sentences a lesson shows as wrong, under `breaks`, are left out. A lesson's words still choose the sense, the slot and the note; the file only says what the language allows. Run `build` again after adding words to a lesson. Mandarin and Japanese have no file yet.

## pack.json

`format`, `id` (the folder's name), `language` (`zh-Hans`, `es`, `fr`, `de` or `pt`), `name`, `about`, `version`, then:

- `lessons`: in order, each with `id`, `name`, `title`, `file`, `needs` (the lesson whose test opens it, or null) and `checked` (null until the lesson has been compared with a second source, then `{"against", "by", "on"}`; the app shows which).
- `planned`: what comes next, by name and title. Shown locked, never loaded.
- `credits`: one entry per borrowed source, with every field filled: `id`, `title`, `author`, `license`, `license_url`, `url`, `used_for`, `changes`. Any sentence, word, text or drawing taken from it carries `"src": "<id>"`. One item names one source, so a share-alike text and a noncommercial share-alike text are never blended. No-derivatives licenses are refused. No `src` means the item was written for Twiglot.

## A lesson

Top level: `id`, `language`, `name`, `title`, `intro`, `can`, `credit`, `slots`, `words`, `dialogue`, `talks`, `idea`, `builder`, `grammar`, `writing` with `writingLead` (Mandarin, Japanese) or `spelling` (the others), `practiceRef`, `practice`, `test`.

- **Can**: one line, at most 140 letters, on what the learner can say after the lesson. The path of lessons is measured by these.
- **Words a lesson brings**: at most 40 new ones, and from the second lesson on at least 10 from the lessons before it, so that old words keep being used.
- **Slots**: `[{"key", "name", "about"}]`, in sentence order.
- **A sentence**: `{"s": ["我"], "a": ["也", "不"], "v": ["知道"], "end": "！", "en": "I don't know either!"}`. One list of tokens per slot, plus `c` (what stands in front of the slots), `x` (a phrase outside them) and `hl` (the slot to mark).
- **A token**: in Mandarin and Japanese a word of the list, with its reading after a slash when it differs (`不/bú`). In the other languages the word as it stands, marks and capitals included (`¿Trabajan`), with a gloss after a slash when it differs there (`trabaja/you-work`).
- **A word**: `gl` (gloss), `cue` (how a test asks for it), `pos`, `slot`, `note`; `py` (the reading: pinyin in Mandarin, romaji in Japanese) and `alt`, other readings a typed answer may use, such as kana; `alt` spellings and `forms` in the other languages. A form shows where its ending starts: `["trabaj-o", "I-work"]`. A third entry says who the form goes with, where one form serves several people, and the word's page shows it in place of the gloss: `["parl-e", "speak", "je, il, elle, on"]`. A French word that shrinks before a vowel is a token of its own, listed as an `alt` and ending in ’ (`j’`, `n’`): it is written and spoken joined to the next word.
- **Talks** (optional): `talks` is a list of further dialogues in the lesson's words and those of the lessons before it, each with `title`, `scene` and `lines` as `dialogue` has them, and each between two speakers. They are for the conversation check, where the learner takes one speaker's part: the lesson's pages never show them, and they are never tested. A line of any dialogue may carry `also`, other ways to say it that a conversation takes as right, written as a test's typed answers are: lists of words in Mandarin and Japanese, and in the other languages text in which `[Eu]` marks a word that may be left out.
- **Builder**: `controls` (`pick` or `switch`), `start`, `off`, `say` (the first line whose `when` holds), and `rows`: every sentence the controls can make, keyed by their values joined with `|`.
- **Grammar**: `title`, `idea`, `focus`, `examples`, `notice`, `breaks`, `compare`, and optionally `table` and `nest`.
- **Writing** (Mandarin characters, Japanese kana and kanji): `ch`, and one entry per stroke in `strokes` (an SVG path through the stroke's middle, on a 100 by 100 square), `names` and `hints`. Real stroke outlines go in `outlines` when they come.
- **Casual** (optional): `casual` holds `title`, `idea` (paragraphs) and `items`, the lesson's own words as they are said among friends and typed online. An item has `said`, `en`, `note` and `where` (`spoken`, `slang`, `idiom` or `texting`, shown as Online), `py` in Mandarin, `plain` when the lesson teaches a standard form of it, and `say` when what is spoken differs from what is typed (`666` is said 六六六). A `texting` item with no `say` has no play button. It is its own part of the lesson after the grammar, and it is never tested.
- **Spelling**: `rules`, and a `drill` of words cut into `syl` with the `strong` one counted from 0. The drill asks for whatever `drillAbout` says (the stressed syllable in Spanish, the silent letters in French); `drillMiss` is what a wrong tap is told, where the Spanish wording does not fit.
- **Practice**: `order`, `choose`, `judge` or `write`. Never scored.
- **Test**: `pass` (0.8), `texts`, and `parts` with `key`, `part` (what to review), `name`, `how`, `ask` (how many to draw), `items`, and `words` (asked from their meaning). Questions are `type`, `choose` or `hand`. A Mandarin or Japanese answer is a list of tokens. A Spanish answer can hold choices: `[Yo] vivo {aquí|acá}`. `exact` makes accents count. A part with `ask` holds at least three more questions than it asks: a lesson page asks three of them first (Try it), and the test should still have fresh ones.
- No question, name or `how` may show its own answer. A character is never shown before it has been written or given up.
