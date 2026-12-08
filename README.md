# profanity-list

> **⚠️ Warning: 18+ only.** This repository contains offensive, explicit and hateful language, including slurs and sexual terms. It isn't suitable for minors or for anyone who may be upset by such content. The words are listed only so apps can block them.

Free profanity lists for apps that need to filter or block words users type.

**Live demo:** https://snw.com.au/demos/profanity-filter (18+)

## Why
We use these lists in our own apps to stop unwanted words being used or seen: in usernames, chat, comments and anything else people can type. We're sharing them so other developers can do the same.

## Files
- `words.json` — single-word terms (4,032).
- `phrases.json` — multi-word terms (668).
- `strong.json` — strong words that are safe to match inside other words (15).
- `allow.json` — real words that contain a strong word, to let through (e.g. Scunthorpe, snigger).

Each file is a sorted JSON array of lowercase strings, with no duplicates. A term is in only one file.

## Usage

### Basic check (whole words)
```js
import words from './words.json' with { type: 'json' };
import phrases from './phrases.json' with { type: 'json' };

const wordSet = new Set(words);

function hasProfanity(input) {
  const text = input.toLowerCase();
  const tokens = text.split(/[^\p{L}\p{N}@$!+]+/u).filter(Boolean);
  const padded = ` ${tokens.join(' ')} `;
  return tokens.some(t => wordSet.has(t)) ||
         phrases.some(p => padded.includes(` ${p} `));
}

hasProfanity('what an ass');   // true
hasProfanity('maths class');   // false, "class" is a different word
```

Always match whole words. If you match parts of words, `ass` blocks "class" and "passage", and `cum` blocks "document". This is known as the Scunthorpe problem.

### Minimum length
Short entries cause the most false positives. You can skip them:
```js
const MIN_LENGTH = 4;
const wordSet = new Set(words.filter(w => w.length >= MIN_LENGTH));
```

### Allowlist
Let through words your app needs, even if they're in the list:
```js
const allow = new Set(['scunthorpe', 'cockpit', 'dick']); // e.g. "Dick" as a name
const wordSet = new Set(words.filter(w => !allow.has(w)));
```

### Identity words
Some entries are usually neutral words for who someone is. Blocking them can stop people talking about themselves. Decide whether your app should block them or let them through:
```js
const IDENTITY = [
  'gays', 'gayz', 'lesbian', 'bisexual', 'homosexual', 'queer', 'enby',
  'blacks', 'whites', 'slav', 'blind',
];

// Let them through (recommended for chat and comments)
const wordSet = new Set(words.filter(w => !IDENTITY.includes(w)));

// Or keep blocking them (e.g. for usernames)
const strictSet = new Set(words);
```

Slurs such as `tranny`, `negro` and `retard` aren't in this list, so they stay blocked.

### Words run together
Whole-word matching misses words joined to others, like "acunt" or "ufuckwit". `strong.json` is a short list of strong words that almost never appear inside innocent words, so it's safe to match them anywhere. `allow.json` lists the few real words that contain them.
```js
import strong from './strong.json' with { type: 'json' };
import allow from './allow.json' with { type: 'json' };

function hasStrong(input) {
  return input.toLowerCase().split(/[^\p{L}\p{N}@$!+]+/u).some(t =>
    !allow.some(a => t.includes(a)) && strong.some(s => t.includes(s)));
}

hasStrong('i am acunt');      // true
hasStrong('Scunthorpe');      // false
```

Don't do this with the main list: short words like `ass`, `cum` and `tit` would block class, document and title. Each word in `strong.json` was checked against a 370,000-word English dictionary.

### Catching disguised words
People get around filters with symbols and spaces. Normalise the text and check it as well as the original:
```js
const LEET = { '@': 'a', '4': 'a', '3': 'e', '1': 'i', '!': 'i', '0': 'o', '5': 's', '$': 's', '7': 't', '+': 't' };

function normalise(input) {
  return input
    .toLowerCase()
    .normalize('NFD').replace(/\p{M}/gu, '')   // fück -> fuck
    .replace(/[@4310!5$7+]/g, c => LEET[c])    // @ss -> ass
    .replace(/(.)\1{2,}/g, '$1$1')             // fuuuuck -> fuuck
    .replace(/\b(\w) (?=\w\b)/g, '$1');        // f u c k -> fuck
}

const blocked = hasProfanity(input) || hasProfanity(normalise(input));
```

Normalising catches more, but it also blocks more by mistake, for example "l33t" becomes "leet". Test it with your own users' text.

The lists already include common leetspeak spellings (`5h1t`, `@ss`), so the basic check catches many of them without normalising.

## Sources
Merged from several public lists, then normalised (lowercased, trimmed) and de-duplicated.

## License
MIT. See `LICENSE`. Made by [SNW Labs](https://snw.com.au). Co-author: [bellidux-dev](https://github.com/bellidux-dev).

## Contributing
Open a PR. Keep the files sorted, lowercase and free of duplicates. Single words go in `words.json`, and anything with a space goes in `phrases.json`.
