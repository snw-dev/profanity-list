# profanity-list

> **⚠️ Warning: 18+ only.** This repository contains offensive, explicit and hateful language, including slurs and sexual terms. It isn't suitable for minors or for anyone who may be upset by such content. The words are listed only so apps can block them.

Free profanity lists for apps that need to filter or block words users type.

## Why
We use these lists in our own apps to stop unwanted words being used or seen: in usernames, chat, comments and anything else people can type. We're sharing them so other developers can do the same.

## Files
- `words.json` — single-word terms (4,039).
- `phrases.json` — multi-word terms (668).

Each file is a sorted JSON array of lowercase strings, with no duplicates. A term is in only one file.

## Usage
```js
import words from './words.json' assert { type: 'json' };
import phrases from './phrases.json' assert { type: 'json' };

const wordSet = new Set(words);
const text = input.toLowerCase();
const hit =
  text.split(/[^\p{L}\p{N}@$!]+/u).some(w => wordSet.has(w)) ||
  phrases.some(p => text.includes(p));
```

Match whole words, not substrings. Some short entries (`we`, `uk`, `st`, `ho`) are everyday words and will cause false positives if you match them inside other words. Remove any terms that don't suit your app.

Includes leetspeak variants (`5h1t`, `@ss`).

## Sources
Merged from several public lists, then normalised (lowercased, trimmed) and de-duplicated.

## License
MIT. See `LICENSE`.

## Contributing
Open a PR. Keep the files sorted, lowercase and free of duplicates. Single words go in `words.json`, and anything with a space goes in `phrases.json`.
