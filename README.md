<p align="center">
  <img src="https://raw.githubusercontent.com/master-wayne7/safe_text/refs/heads/main/assets/image/safeText.png" alt="SafeText Banner">
</p>

<p align="center">
  <a href="https://pub.dev/packages/safe_text"><img src="https://img.shields.io/pub/v/safe_text.svg" alt="pub version"></a>
  <a href="https://pub.dev/packages/safe_text"><img src="https://img.shields.io/pub/likes/safe_text?logo=flutter" alt="pub likes"></a>
  <a href="https://pub.dev/packages/safe_text/score"><img src="https://img.shields.io/pub/points/safe_text?logo=flutter" alt="pub points"></a>
  <a href="https://github.com/master-wayne7/safe_text/actions"><img src="https://github.com/master-wayne7/safe_text/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT license"></a>
</p>

<p align="center">
  <a href="https://pub.dev/packages/safe_text"><img src="https://img.shields.io/badge/platform-android%20%7C%20ios%20%7C%20web%20%7C%20macos%20%7C%20linux%20%7C%20windows-lightgrey" alt="platforms"></a>
</p>

A high-performance pure Dart package for filtering offensive language (profanity) and detecting phone numbers. Powered by the **Aho-Corasick** algorithm for `O(N)` single-pass scanning across 80+ languages and 55,000+ curated words.

> 💙 Find SafeText useful? A [like on pub.dev](https://pub.dev/packages/safe_text) or [star on GitHub](https://github.com/master-wayne7/safe_text) helps others discover it.

---

## Table of Contents

- [Table of Contents](#table-of-contents)
- [Features](#features)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [API Reference](#api-reference)
  - [`SafeTextFilter.init`](#safetextfilterinit)
  - [`SafeTextFilter.isInitialized` \& `SafeTextFilter.reset`](#safetextfilterisinitialized--safetextfilterreset)
  - [`SafeTextFilter.filterText`](#safetextfilterfiltertext)
    - [Masking Strategies](#masking-strategies)
  - [`SafeTextFilter.containsBadWord`](#safetextfiltercontainsbadword)
    - [Keeping the legacy word list](#keeping-the-legacy-word-list)
  - [`PhoneNumberChecker.containsPhoneNumber`](#phonenumbercheckercontainsphonenumber)
- [Supported Languages](#supported-languages)
- [How it Works](#how-it-works)
- [Migrating from v1.x](#migrating-from-v1x)
- [Limitations](#limitations)
- [Contributing](#contributing)
- [Data Source](#data-source)
- [Authors](#authors)
- [Contributors](#contributors)

---

## Features

- Scans thousands of bad words in a single pass of the input text.
- Catches common character substitutions: `@→a`, `4→a`, `3→e`, `0→o`, `$→s`, and more.
- Detects phone numbers in digits, words, mixed formats, and multiplier words (e.g., "triple five").
- Multiple masking strategies — full (`******`), partial (`f**k`), or custom replacement (`[censored]`).
- Customizable — add your own words or exclude specific phrases.
- No setup required — lazily auto-initializes with the full `Language.english` word list (~13k words) on first use; `init` is optional.
- Fast — a short message filters in ~10µs, and a phone check on even an ~87k-character text takes ~2ms, so everything is safe to call on the UI thread.
- Works on Android, iOS, Web, macOS, Linux, and Windows.

---

## Installation

Add `safe_text` to your project using the Dart CLI:

```bash
dart pub add safe_text
```

Or manually add it to your `pubspec.yaml`:

```yaml
dependencies:
  safe_text: ^3.1.2
```

Then run:

```bash
dart pub get
```

---

## Quick Start

```dart
import 'package:safe_text/safe_text.dart';

void main() async {
  // Optional: initialize once at app startup with a specific language.
  // If you skip this, the filter lazily auto-initializes with the full
  // Language.english word list (lib/data/en.dart, ~13k words) on first use —
  // not the small legacy constants/badwords.dart list from v1.x/v2.x.
  SafeTextFilter.init(language: Language.english);

  // Filter profanity (full masking — default)
  final clean = SafeTextFilter.filterText(text: "What the f@ck!");
  print(clean); // "What the ****!"

  // Partial masking — keeps first & last characters for 4+ letter words
  final partial = SafeTextFilter.filterText(
    text: "What the f@ck!",
    strategy: const MaskStrategy.partial(),
  );
  print(partial); // "What the f**k!"

  // Custom replacement
  final custom = SafeTextFilter.filterText(
    text: "What the f@ck!",
    strategy: const MaskStrategy.custom(replacement: '[censored]'),
  );
  print(custom); // "What the [censored]!"

  // Check for bad words
  final hasBad = SafeTextFilter.containsBadWord(text: "Some bad input");
  print(hasBad); // true or false

  // Detect phone numbers
  final hasPhone = await PhoneNumberChecker.containsPhoneNumber(
    text: "Call me at nine 7 eight 3 triple four",
  );
  print(hasPhone); // true
}
```

---

## API Reference

### `SafeTextFilter.init`

**Optional.** Builds the Aho-Corasick trie from the selected word list(s). If you never call it, the filter lazily auto-initializes with `Language.english` (`lib/data/en.dart`, ~13k words) on first use of `filterText` / `containsBadWord`. Call it explicitly when you want a specific language or combination.

> **Upgrading from v2.x?** In 2.x, an app that never called `init` fell back to the small legacy list in `constants/badwords.dart` (~1.7k words). As of 3.0.0, an uninitialized filter now lazily loads the full `Language.english` list instead — a much larger, different word list. If your app relied on the old, smaller list (e.g. `"adult"` was previously not flagged), see [below](#keeping-the-legacy-word-list) for how to opt back into it.

```dart
// Single language
SafeTextFilter.init(language: Language.english);

// Custom combination
SafeTextFilter.init(languages: [Language.english, Language.hindi, Language.spanish]);

// All 75+ languages
SafeTextFilter.init(language: Language.all);
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `language` | `Language?` | `Language.english` | A single language to load. Use `Language.all` to load every language. Ignored when `languages` is provided. |
| `languages` | `List<Language>?` | `null` | A custom list of languages. Takes precedence over `language`. |

> **Note:** If neither parameter is provided, the filter defaults to `Language.english`.

### `SafeTextFilter.isInitialized` & `SafeTextFilter.reset`

Check initialization status or reset loaded word lists dynamically (e.g., when switching languages). Because `init` auto-initializes on first use, you generally don't need to guard calls with `isInitialized` — but it's available if you want to check, and `reset()` lets you reload with a different language:

```dart
// Reset state to reload with a different language
SafeTextFilter.reset();
SafeTextFilter.init(language: Language.spanish);
```

---

### `SafeTextFilter.filterText`

Synchronous. Returns the input text with matched bad words masked according to the chosen `MaskStrategy`.

```dart
// Full masking (default)
String result = SafeTextFilter.filterText(
  text: "Hello b4dass world!",
  extraWords: ["badterm"],      // optional: add custom words
  excludedWords: ["bass"],      // optional: never filter these
  useDefaultWords: true,        // use the built-in word list
);
// Result: "Hello ****** world!"

// Partial masking
String partial = SafeTextFilter.filterText(
  text: "Hello b4dass world!",
  strategy: const MaskStrategy.partial(),
);
// Result: "Hello b****s world!"

// Custom replacement
String custom = SafeTextFilter.filterText(
  text: "Hello b4dass world!",
  strategy: const MaskStrategy.custom(), // defaults to "[censored]"
);
// Result: "Hello [censored] world!"
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `text` | `String` | **required** | The input string to process. |
| `extraWords` | `List<String>?` | `null` | Additional words to filter on top of (or instead of) the built-in list. |
| `excludedWords` | `List<String>?` | `null` | Words that must never be filtered, even if they appear in the list. Case-insensitive, and also covers leet-speak spellings (excluding `badass` also allows `b4dass`). |
| `useDefaultWords` | `bool` | `true` | Include the built-in language word list. Set to `false` to use only `extraWords`. |
| `strategy` | `MaskStrategy?` | `null` (defaults to `MaskStrategy.full()`) | Masking strategy. See [Masking Strategies](#masking-strategies) below. |
| `fullMode` | `bool` | `true` | **Deprecated.** Use `strategy` instead. `true` maps to `MaskStrategy.full()`, `false` maps to `MaskStrategy.partial()`. |
| `obscureSymbol` | `String` | `*` | **Deprecated.** Pass `obscureSymbol` via `MaskStrategy.full()` or `MaskStrategy.partial()` instead. |

> **Precedence:** When `strategy` is provided, it takes full precedence over the deprecated `fullMode` and `obscureSymbol` parameters. When `strategy` is omitted, `fullMode: true` maps to `MaskStrategy.full(obscureSymbol: obscureSymbol)` and `fullMode: false` maps to `MaskStrategy.partial(obscureSymbol: obscureSymbol)`.

#### Masking Strategies

| Strategy | Constructor | Output Example | Description |
|---|---|---|---|
| Full | `MaskStrategy.full(obscureSymbol: '*')` | `badass` → `******` | Replaces every character with the obscure symbol. |
| Partial | `MaskStrategy.partial(obscureSymbol: '*')` | `damn` → `d**n`, `ass` → `a**` | Keeps first character visible. For 4+ letter words, also keeps the last character. |
| Custom | `MaskStrategy.custom(replacement: '[censored]')` | `badass` → `[censored]` | Replaces the entire word with a fixed string. |

> **Note:** `obscureSymbol` must be exactly one character. This is enforced via `assert` in debug mode — a multi-character string will trigger an `AssertionError` during development.

---

### `SafeTextFilter.containsBadWord`

Synchronous. Returns `true` if the text contains at least one filtered word.

```dart
bool hasBadWord = SafeTextFilter.containsBadWord(
  text: "Don't be a pendejo",
  extraWords: ["badterm"],   // optional
  excludedWords: ["pend"],   // optional
  useDefaultWords: true,     // optional
);
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `text` | `String` | **required** | The input string to check. |
| `extraWords` | `List<String>?` | `null` | Additional words to check against. |
| `excludedWords` | `List<String>?` | `null` | Words to ignore even if matched. Case-insensitive. |
| `useDefaultWords` | `bool` | `true` | Include the built-in word list in the check. |

#### Keeping the legacy word list

If your app depends on the smaller v1.x/v2.x fallback list (`constants/badwords.dart`, ~1.7k words) instead of the full `Language.english` list (~13k words) that 3.0.0 lazily auto-initializes with, opt out of the default list and pass the legacy one in explicitly:

```dart
import 'package:safe_text/constants/badwords.dart';

bool hasBadWord = SafeTextFilter.containsBadWord(
  text: text,
  useDefaultWords: false,
  extraWords: badWords, // the legacy list from constants/badwords.dart
);
```

---

### `PhoneNumberChecker.containsPhoneNumber`

Returns a `Future<bool>`. The check runs on the calling thread on every platform, including web. It is a single linear scan (~2µs for a chat message, ~2ms for ~87k characters), so it won't drop frames.

Detects phone numbers expressed as:
- Pure digits: `9783444`
- Separated digits: `978-344-4444`, `(978) 344 4444`, `+1 978.344.4444`
- Word-based: `nine seven eight three four four four`
- Mixed: `9 seven 8 3444`
- Multiplier words: `nine seven eight three triple four`

Only numbers that appear next to each other are combined: any other word ends the current number. So `"I have 3 cats, 4 dogs, born 2019"` is **not** a phone number, while `"call 9876543210 or 9123456780"` is.

Supported multiplier words: `double`, `triple`, `quadruple`, `quintuple`, `sextuple`, `septuple`, `octuple`, `nonuple`, `decuple`.

```dart
bool hasPhone = await PhoneNumberChecker.containsPhoneNumber(
  text: "Call me at nine 7 eight 3 triple four",
  minLength: 7,   // minimum digit count to be considered a phone number
  maxLength: 15,  // maximum digit count
);
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `text` | `String` | **required** | The input string to check. |
| `minLength` | `int` | `7` | Minimum number of digits for a valid phone number. |
| `maxLength` | `int` | `15` | Maximum number of digits for a valid phone number. |

---

## Supported Languages

Pass any of these `Language` enum values to `SafeTextFilter.init`. Use `Language.all` to load every language simultaneously.

<details>
<summary>View all 82 supported languages</summary>

| Enum | Language |
|---|---|
| `Language.afrikaans` | Afrikaans |
| `Language.amharic` | Amharic |
| `Language.arabic` | Arabic |
| `Language.azerbaijani` | Azerbaijani |
| `Language.belarusian` | Belarusian |
| `Language.bulgarian` | Bulgarian |
| `Language.catalan` | Catalan |
| `Language.cebuano` | Cebuano |
| `Language.czech` | Czech |
| `Language.welsh` | Welsh |
| `Language.danish` | Danish |
| `Language.german` | German |
| `Language.dzongkha` | Dzongkha |
| `Language.greek` | Greek |
| `Language.english` | English |
| `Language.esperanto` | Esperanto |
| `Language.spanish` | Spanish |
| `Language.estonian` | Estonian |
| `Language.basque` | Basque |
| `Language.persian` | Persian |
| `Language.finnish` | Finnish |
| `Language.filipino` | Filipino |
| `Language.french` | French |
| `Language.scottishGaelic` | Scottish Gaelic |
| `Language.galician` | Galician |
| `Language.hindi` | Hindi |
| `Language.croatian` | Croatian |
| `Language.hungarian` | Hungarian |
| `Language.armenian` | Armenian |
| `Language.indonesian` | Indonesian |
| `Language.icelandic` | Icelandic |
| `Language.italian` | Italian |
| `Language.japanese` | Japanese |
| `Language.kabyle` | Kabyle |
| `Language.kannada` | Kannada |
| `Language.khmer` | Khmer |
| `Language.korean` | Korean |
| `Language.latin` | Latin |
| `Language.lithuanian` | Lithuanian |
| `Language.latvian` | Latvian |
| `Language.maori` | Maori |
| `Language.macedonian` | Macedonian |
| `Language.malayalam` | Malayalam |
| `Language.mongolian` | Mongolian |
| `Language.marathi` | Marathi |
| `Language.malay` | Malay |
| `Language.maltese` | Maltese |
| `Language.burmese` | Burmese |
| `Language.dutch` | Dutch |
| `Language.norwegian` | Norwegian |
| `Language.norfuk` | Norfuk / Pitcairn |
| `Language.piapoco` | Piapoco |
| `Language.polish` | Polish |
| `Language.portuguese` | Portuguese |
| `Language.romanian` | Romanian |
| `Language.kriol` | Kriol |
| `Language.russian` | Russian |
| `Language.slovak` | Slovak |
| `Language.slovenian` | Slovenian |
| `Language.samoan` | Samoan |
| `Language.albanian` | Albanian |
| `Language.serbian` | Serbian |
| `Language.swedish` | Swedish |
| `Language.tamil` | Tamil |
| `Language.telugu` | Telugu |
| `Language.tetum` | Tetum |
| `Language.thai` | Thai |
| `Language.klingon` | Klingon |
| `Language.tongan` | Tongan |
| `Language.turkish` | Turkish |
| `Language.ukrainian` | Ukrainian |
| `Language.uzbek` | Uzbek |
| `Language.vietnamese` | Vietnamese |
| `Language.yiddish` | Yiddish |
| `Language.chinese` | Chinese |
| `Language.zulu` | Zulu |
| `Language.bengali` | Bengali |
| `Language.gujarati` | Gujarati |
| `Language.punjabi` | Punjabi |
| `Language.swahili` | Swahili |
| `Language.urdu` | Urdu |
| `Language.all` | All of the above |

</details>

---

## How it Works

**Legacy approach (v1.x):** For each bad word in a list of 10,000+ words, run a separate regex scan over the entire input — `O(W × N)` where W is the word count.

**v2.0.0 approach:** The Aho-Corasick algorithm builds a Finite State Automaton (Trie) once from the entire word list. The engine then scans the input **exactly once**, matching all patterns simultaneously in `O(N)` time where N is the length of the text — regardless of how many words are in the list.

```
Input text  ──► [Normalizer] ──► [Aho-Corasick FSA] ──► Match ranges ──► [StringBuffer] ──► Filtered text
                  (leet-speak)     (single O(N) pass)    (merged)         (single-pass)
```

Leet-speak normalization only applies to plain-letter entries, so `f@ck` and `fvck` match `fuck`. Entries that themselves contain digits or symbols (e.g. `2g1c`, or Arabizi words like `3ars` where digits stand for Arabic letters) are matched exactly as written in a second, smaller trie, so they never turn ordinary words like `ears` into matches.

---

## Migrating from v1.x

The original `SafeText` class is still available but marked `@Deprecated`. It internally delegates to the new classes. Migrate when ready:

| v1.x | v2.0.0 |
|---|---|
| `SafeTextFilter.init(...)` | Recommended — call once at startup. If skipped, `containsBadWord`/`filterText` fall back to the small legacy `constants/badwords.dart` list (~1.7k words) instead of the full multilingual dataset. |
| `SafeText.filterText(text: ...)` | `SafeTextFilter.filterText(text: ...)` |
| `await SafeText.containsBadWord(text: ...)` | `SafeTextFilter.containsBadWord(text: ...)` |
| `await SafeText.containsPhoneNumber(text: ...)` | `await PhoneNumberChecker.containsPhoneNumber(text: ...)` |

**Before:**
```dart
// v1.x — no init required, but slow
bool bad = await SafeText.containsBadWord(text: "some input");
```

**After:**
```dart
// v2.0.0 — init once, then use anywhere
SafeTextFilter.init(language: Language.english); // once, e.g. in main()
bool bad = SafeTextFilter.containsBadWord(text: "some input");
```

> **3.0.0 changed this again:** `init` became fully optional. If you never call it, the filter now lazily auto-initializes with the *full* `Language.english` list (~13k words) — not the small legacy list above. See [Keeping the legacy word list](#keeping-the-legacy-word-list) if you're upgrading from 2.x and relied on the smaller fallback.

---

## Limitations

- **Skipping `init` is not behavior-preserving across major versions.** An uninitialized filter now lazily loads the full `Language.english` list (~13k words); in 2.x, an uninitialized filter fell back to the small legacy `constants/badwords.dart` list (~1.7k words) instead. If you're upgrading from 2.x, see [Keeping the legacy word list](#keeping-the-legacy-word-list).
- **Phone number detection is English-word based.** Words like "nine", "triple", etc. are English only — the detector does not parse written numbers in other languages.
- **False positives on technical terms.** Short words in the filter list may match substrings of unrelated technical terms. Use `excludedWords` to suppress known false positives.

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for the full guidelines. The short version:

1. Clone the repo and check out the `develop` branch.
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Add tests for any new behaviour.
4. Run checks before submitting:
   ```bash
   dart analyze
   dart test
   ```
5. Open a pull request targeting `develop`. Ensure CI passes.

For major changes, please open an issue first to discuss the approach.

---

## Data Source

SafeText uses the [List of Dirty, Naughty, Obscene, and Otherwise Bad Words](https://github.com/LDNOOBWV2/List-of-Dirty-Naughty-Obscene-and-Otherwise-Bad-Words_V2) dataset:

- **80+ dialects and languages**
- **55,000+ curated words**

We are grateful to the contributors of this dataset for providing a robust multilingual foundation.

---

## Authors

<p align="center">
  <a href="https://github.com/master-wayne7">
    <img src="https://github.com/master-wayne7.png" width="100" height="100" style="border-radius:50%" alt="Ronit Rameja">
    <br />
    <sub><b>Ronit Rameja</b></sub>
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/ronit-rameja-8a708b252/">LinkedIn</a> •
  <a href="https://github.com/master-wayne7/safe_text/issues">Report an Issue</a> •
  <a href="https://github.com/master-wayne7/safe_text/discussions">Discussions</a> •
  <a href="https://www.buymeacoffee.com/ronitrameja">Buy me a coffee</a>
</p>

---

## Contributors

Thanks to everyone who has contributed to SafeText!

<p align="center">
  <a href="https://github.com/master-wayne7/safe_text/graphs/contributors">
    <img src="https://stg.contrib.rocks/image?repo=master-wayne7/safe_text" alt="Contributors" />
  </a>
</p>

<p align="center">
  <i>Made with <a href="https://contrib.rocks">contrib.rocks</a></i>
</p>
