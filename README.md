# vscode-foreign-char-search

Useful Unicode regex patterns for searching and filtering non-target language characters in VS Code.  
Ideal for multilingual projects, translation files, and UI validation.

---

## Purpose

This repository provides ready-to-use regular expressions for detecting characters from specific language groups using VS Code's search panel.  
It helps identify unintended or unsupported characters in multilingual codebases, translation files, or user-generated content.

To use in VS Code, enable **"Use Regular Expression"** (`.*`) in the search panel.

 // Detects non-English characters
```regex
[^\u0021-\u007F]
```
---

## Unicode Character Ranges by Language

### English (Basic Latin)
- **Latin Alphabet and Symbols**: `U+0021 - U+007F`  
  Regex: `[!-~]`
```regex
[\u0021-\u007F] 
```
If it's code, there may not be much point in searching for it.

---

### Western European Languages (French, German, Spanish, Italian, etc.)
- **Latin-1 Supplement**: `U+0080 - U+00FF`  
  Includes: `é`, `ñ`, `ü`, `ç`, `ß`, etc.  
  Regex: `[À-ÿ]`
```regex
[\u0080-\u00FF]
```


- **Latin Extended-A**: `U+0100 - U+017F`  
  Central/Eastern European diacritics  
  Regex: `[Ā-ſ]`
```regex
[\u0100-\u017F]
```

- **Latin Extended-B**: `U+0180 - U+024F`  
  Additional phonetic and minority language characters  
  Regex: `[ƀ-ɏ]`
```regex
[\u0180-\u024F]
```

---


### Greek
- **Greek and Coptic**: `U+0370 - U+03FF`  
  Regex: `[Ͱ-Ͽ]`
```regex
[\u0370-\u03FF]
```
---

### Cyrillic (e.g., Russian, Ukrainian)
- **Cyrillic**: `U+0400 - U+04FF`  
  Regex: `[Ѐ-ӿ]`
```regex
[\u0400-\u04FF]
```
---

### Arabic
- **Arabic**: `U+0600 - U+06FF`  
  Regex: `[؀-ۿ]`
```regex
[\u0600-\u06FF]
```
---

### Hebrew
- **Hebrew**: `U+0590 - U+05FF`  
  Regex: `[֐-׿]`
```regex
[\u0590-\u05FF]
```
---


### Japanese
- **Hiragana**: `U+3040 - U+309F` → `[ぁ-ん]`  
- **Katakana**: `U+30A0 - U+30FF` → `[ァ-ヶ]`  
- **Kanji (CJK Unified Ideographs)**: `U+4E00 - U+9FFF` → `[一-龯]`

Use these patterns in VS Code's search panel with **"Use Regular Expression"** (`.*`) enabled.
```regex
[\u3040-\u309F\u30A0-\u30FF\u4E00-\u9FAF]
```

### Chinese
- **CJK Unified Ideographs**: `U+4E00 - U+9FFF`  
  (Shared with Japanese Kanji)  
  Regex: `[一-龯]`
```regex
[\u4E00-\u9FFF]
```
---

CJK Unified Ideographs is a character set consisting of 20,902 characters that integrates the Chinese (GB standard and TCA standard), Japanese (JIS standard), and Korean (KS standard) ideographic standards. Its name comes from the initials of China, Japan, and Korea.



### Korean
- **Hangul Syllables**: `U+AC00 - U+D7AF`  
  Regex: `[가-힣]`
```regex
[\uAC00-\uD7AF]
```
---

### Hindi (Devanagari)
- **Devanagari**: `U+0900 - U+097F`  
  Regex: `[ऀ-ॿ]`
```regex
[\u0900-\u097F]
```
---

### Thai
- **Thai**: `U+0E00 - U+0E7F`  
  Regex: `[ก-๛]`
```regex
[\u0E00-\u0E7F]
```
---

## Tips

- To **detect non-English characters**, try:  
  ```regex
  [^\x00-\x7F]
---





Advantages of Unicode Search
1. Accurate, Language-Independent Detection
Since Unicode Search is based on the internal code point, rather than the character's "appearance," there is no ambiguity.

Example: Even characters that look similar to English, such as é and ü, can be clearly identified as non-English.

2. Write Multilingual Regular Expressions
Handle different writing systems, such as Japanese, Korean, and Arabic, all at once.

Example: [\u3040-\u309F\u30A0-\u30FF\u4E00-\u9FAF] will detect the entire Japanese language.

3. Fast and Lightweight Searching in VS Code
Searching using Unicode ranges is more efficient than string comparison.

Especially ideal for checking translation files and UI labels.

4. Effective at Detecting Unintentional Characters
Easily find characters from other languages ​​that may have been mixed in through copy-paste or external input.

For example, if an English UI label contains (full-width brackets) or kanji characters, you can quickly detect them.

5. Negative Searches with Regular Expressions
You can easily write the opposite condition, such as "I want to detect characters other than English."




