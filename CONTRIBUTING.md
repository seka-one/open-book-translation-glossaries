# Contributing to Open Book Translation Glossaries

Thank you for helping make long-form book, novel, and non-fiction translation more consistent across languages!

All glossaries and style checklists in this repository are released under **[CC0 1.0 Universal (Public Domain)](LICENSE)** so readers, independent authors, translators, Calibre users, LLM prompt builders, and reading platforms can reuse them freely with zero friction.

---

## What We Welcome

- **New domain or genre glossaries** (e.g., German sci-fi, Arabic classical prose, Vietnamese webnovels, Russian historical fiction, academic psychology, legal/economic non-fiction).
- **Refinements to existing CSV rows** — clearer idiomatic translations, disambiguation notes for homographs, or regional variants (e.g., Latin American vs. Castilian Spanish, Formal vs. Casual Indonesian).
- **Pre-translation & consistency checklists** that help readers prevent name drift, pronoun flipping, or broken EPUB markup.

## What We Do Not Accept

- **Copyrighted book text or pirated excerpts.** Keep entries strictly to terminology, honorifics, genre conventions, and public-domain / generic examples.
- **Unverified raw machine-translated lists.** Every entry should reflect how human translators or experienced bilingual readers actually render the term in context.
- **Promotional spam.** Tool mentions in guides must stay objective and helpful to readers.

---

## Required CSV Format

Every file under `glossaries/` **must** be valid **UTF-8** (Unix `LF` line endings, no BOM) with this exact 5-column header:

```csv
source_term,preferred_translation,gender_or_type,language_pair,notes
```

### Column Rules

| Column | Purpose | Examples |
| :--- | :--- | :--- |
| `source_term` | Exact word, phrase, honorific, or rule trigger in the source language | `筑基期`, `先輩 (せんぱい)`, `헌터`, `compound interest` |
| `preferred_translation` | Recommended natural rendering to lock across the whole book | `Foundation Establishment`, `Senpai`, `Hunter`, `intérêts composés` |
| `gender_or_type` | Grammatical gender, entity category, or rule type | `realm`, `title (neutral)`, `noun (m.)`, `pronoun_rule`, `checklist` |
| `language_pair` | ISO-639-1 pair (`src-tgt`) or `multi` for cross-language checklists | `zh-en`, `ja-en`, `ko-en`, `en-fr`, `en-hi`, `en-id`, `en-am`, `en-es`, `cjk-en`, `multi` |
| `notes` | Context, false-friend warnings, when to localize vs. keep loanword | `Keep capitalized as a cultivation stage; avoid literal 'building base'.` |

### Formatting Hygiene

1. **Quote any field containing commas or quotation marks** (standard RFC 4180 CSV).
2. **No blank rows or empty cells** — every row must populate all 5 columns.
3. **No duplicate `source_term` entries** within the same CSV file.
4. **Naming convention**: `lowercase_snake_case_<src>_<tgt>.csv` inside the appropriate category folder.

---

## Local Validation Before Opening a PR

Run this quick Python check from the repository root to verify every CSV parses cleanly:

```bash
python -c "
import csv, pathlib, sys
expected = ['source_term','preferred_translation','gender_or_type','language_pair','notes']
errors = 0
for p in sorted(pathlib.Path('glossaries').rglob('*.csv')):
    with p.open('r', encoding='utf-8', newline='') as f:
        rows = list(csv.reader(f))
    if not rows or rows[0] != expected:
        print(f'BAD HEADER: {p}'); errors += 1; continue
    seen = set()
    for i, r in enumerate(rows[1:], start=2):
        if len(r) != 5 or any(not c.strip() for c in r):
            print(f'BAD ROW {p}:{i} -> {r}'); errors += 1
        if r[0] in seen:
            print(f'DUPLICATE {p}:{i} -> {r[0]}'); errors += 1
        seen.add(r[0])
print(f'Validation finished with {errors} error(s).')
sys.exit(1 if errors else 0)
"
```

---

## Pull Request Checklist

- [ ] All modified or new CSV files pass the Python validation script above with `0 error(s)`.
- [ ] New files are added to the Table of Contents in `README.md`.
- [ ] Translations are human-checked for natural literary flow and register consistency.
- [ ] You agree to dedicate your contribution to the public domain under **CC0 1.0 Universal**.
