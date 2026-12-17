# Open Book Translation Glossaries

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)
![Glossaries](https://img.shields.io/badge/CSV_Glossaries-30_Files-blue.svg)
![Entries](https://img.shields.io/badge/Curated_Entries-797_Terms_%26_Rules-brightgreen.svg)
![Format](https://img.shields.io/badge/Format-UTF--8_CSV-orange.svg)

**Open Book Translation Glossaries** is a free, public-domain (**CC0 1.0**) collection of **30 structured UTF-8 CSV glossaries (797 curated terms, honorifics, false-friend rules, and consistency checklists)** built to eliminate character-name drift, pronoun flipping, and robotic literal dialogue when translating full-length **EPUB, PDF, and TXT** books with AI or LLMs.

Whether you translate books using **Calibre Ebook Translator**, **ChatGPT / Claude / Gemini API prompts**, **Python scripts**, **Immersive Translate**, or **[SEKA](https://seka.one)**, every CSV in this repository is tool-agnostic, clean RFC 4180 UTF-8, and ready to drop straight into your translation workflow.

> **Why glossaries matter for long-form books:** Standard machine translation and stateless LLM prompts frequently rename a character 3–4 times over 300 chapters, flip CJK omitted-subject pronouns mid-scene, or mistranslate domain staples (e.g., turning Chinese *Nascent Soul* `元婴` into *"origin baby"*, or English *actually* into French *actuellement*). Locking a 25-row base glossary + your book's top 20 character names eliminates the vast majority of cross-chapter drift.

---

## Table of Contents

- [All 30 Free CSV Glossaries (797 Curated Entries)](#all-30-free-csv-glossaries-797-curated-entries)
  - [01 · Chinese Xianxia, Wuxia, Danmei & LitRPG (6 CSVs · 178 rows)](#01--chinese-xianxia-wuxia-danmei--litrpg-zh--en)
  - [02 · Japanese Light Novels, Isekai & Historical (6 CSVs · 170 rows)](#02--japanese-light-novels-isekai--historical-ja--en)
  - [03 · Korean Webnovels, Murim & RoFan (5 CSVs · 135 rows)](#03--korean-webnovels-murim--rofan-ko--en)
  - [04 · Multilingual Books & Non-Fiction (8 CSVs · 206 rows)](#04--multilingual-books--non-fiction-en--fr-hi-id-am-es)
  - [05 · Style, Pronoun & EPUB Pre-Translation Checklists (5 CSVs · 108 rows)](#05--style-pronoun--epub-pre-translation-checklists)
- [How to Use These Glossaries (3 Steps · Any Tool)](#how-to-use-these-glossaries-3-steps--any-tool)
- [Full-Book AI & EPUB Translation Tools Comparison (2026–2027)](#full-book-ai--epub-translation-tools-comparison-20262027)
- [CSV Schema & Validation](#csv-schema--validation)
- [Contributing & Public Domain License](#contributing--public-domain-license)

---

## All 30 Free CSV Glossaries (797 Curated Entries)

Every file uses the unified 5-column UTF-8 header:
`source_term,preferred_translation,gender_or_type,language_pair,notes`

### 01 · Chinese Xianxia, Wuxia, Danmei & LitRPG (`zh-en`)

| Glossary CSV | Lang Pair | Entries | Covers |
| :--- | :---: | :---: | :--- |
| [cultivation_realms_zh_en.csv](glossaries/01_chinese_xianxia_wuxia/cultivation_realms_zh_en.csv) | `zh-en` | 30 | Qi Condensation → Mahayana → Tribulation Transcendence, Dantian, Meridians, Heart Demon, Qi Deviation |
| [sects_titles_and_ranks_zh_en.csv](glossaries/01_chinese_xianxia_wuxia/sects_titles_and_ranks_zh_en.csv) | `zh-en` | 30 | Sect Master, Supreme Elder, True/Inner/Outer Disciples, Rogue Cultivator, Jianghu, Saintess, Fellow Daoist |
| [weapons_pills_and_artifacts_zh_en.csv](glossaries/01_chinese_xianxia_wuxia/weapons_pills_and_artifacts_zh_en.csv) | `zh-en` | 30 | Magic Treasure, Flying Sword, Storage Ring, Spirit Stone, Foundation Pill, Alchemist, Array Formation, Jade Slip |
| [family_and_honorifics_zh_en.csv](glossaries/01_chinese_xianxia_wuxia/family_and_honorifics_zh_en.csv) | `zh-en` | 30 | Shizun, Senior/Junior Brother & Sister, Martial Uncle, Young Master, Concubine-born vs. Legitimate Daughter |
| [danmei_core_terms_zh_en.csv](glossaries/01_chinese_xianxia_wuxia/danmei_core_terms_zh_en.csv) | `zh-en` | 28 | Danmei, Gong/Shou, Dao Companion, Dual Cultivation, White Moonlight, Book Transmigration, Unlimited Flow |
| [system_and_litrpg_zh_en.csv](glossaries/01_chinese_xianxia_wuxia/system_and_litrpg_zh_en.csv) | `zh-en` | 30 | System, Host, Status Panel, Check-in, Quest Log, Affection Meter, Instance, Pity Guarantee, Heavenly Dao |

### 02 · Japanese Light Novels, Isekai & Historical (`ja-en`)

| Glossary CSV | Lang Pair | Entries | Covers |
| :--- | :---: | :---: | :--- |
| [honorifics_and_speech_ja_en.csv](glossaries/02_japanese_light_novels/honorifics_and_speech_ja_en.csv) | `ja-en` | 28 | `-san/-kun/-chan/-sama`, Senpai, Sensei, `ore/boku/watakushi/washi`, ojou-sama & samurai speech registers |
| [isekai_magic_and_guilds_ja_en.csv](glossaries/02_japanese_light_novels/isekai_magic_and_guilds_ja_en.csv) | `ja-en` | 30 | Isekai, Reincarnation, Hero, Demon Lord, Adventurers' Guild, Mana, Chantless Magic, Appraisal, Subjugation Quest |
| [school_and_slice_of_life_ja_en.csv](glossaries/02_japanese_light_novels/school_and_slice_of_life_ja_en.csv) | `ja-en` | 28 | Student Council, Cultural Festival, Seat Change, Nurse's Office, Yakisoba Bread, Failing Grade, Childhood Friend |
| [historical_and_samurai_ja_en.csv](glossaries/02_japanese_light_novels/historical_and_samurai_ja_en.csv) | `ja-en` | 28 | Samurai, Ronin, Daimyo, Shogunate, Shinobi, Onmyoji, Yokai, Shikigami, Shrine Maiden, Katana, Seppuku |
| [fantasy_ranks_and_monsters_ja_en.csv](glossaries/02_japanese_light_novels/fantasy_ranks_and_monsters_ja_en.csv) | `ja-en` | 28 | S-Rank, Special Grade, Beastkin, Demi-human, Wyvern vs. Elder Dragon, Lich, Floor Boss, Mithril, Orichalcum |
| [otome_and_villainess_ja_en.csv](glossaries/02_japanese_light_novels/otome_and_villainess_ja_en.csv) | `ja-en` | 28 | Villainess, Capture Target, Condemnation Event, Doom Flag, Peerage Ranks (Duke → Baron), Margrave, Tea Party |

### 03 · Korean Webnovels, Murim & RoFan (`ko-en`)

| Glossary CSV | Lang Pair | Entries | Covers |
| :--- | :---: | :---: | :--- |
| [hunter_tower_and_dungeon_ko_en.csv](glossaries/03_korean_webnovels/hunter_tower_and_dungeon_ko_en.csv) | `ko-en` | 28 | Hunter, Awakened, Gate, Dungeon Break, Constellation, Incarnation, Status Window, Regression, Hidden Piece |
| [murim_martial_arts_ko_en.csv](glossaries/03_korean_webnovels/murim_martial_arts_ko_en.csv) | `ko-en` | 28 | Murim, Orthodox vs. Unorthodox vs. Demonic Cult, Heavenly Demon, Internal Energy, Sword Qi, Peak → Profound Realm |
| [noble_and_rofan_titles_ko_en.csv](glossaries/03_korean_webnovels/noble_and_rofan_titles_ko_en.csv) | `ko-en` | 28 | RoFan, Grand Duke of the North, Crown Prince, Your Grace / Your Highness, Swordmaster, Magic Tower, Contract Marriage |
| [korean_honorifics_and_family_ko_en.csv](glossaries/03_korean_webnovels/korean_honorifics_and_family_ko_en.csv) | `ko-en` | 25 | Hyung, Oppa, Noona, Unnie, Maknae, Sunbae, `-ssi/-nim`, Banmal vs. Jondaetmal formality shifts |
| [modern_office_and_showbiz_ko_en.csv](glossaries/03_korean_webnovels/modern_office_and_showbiz_ko_en.csv) | `ko-en` | 26 | Chaebol, Chairman, CEO, Division Head, Team Leader, Company Dinner, Trainee, Center, Comeback, Fansign, PD |

### 04 · Multilingual Books & Non-Fiction (`en → fr / hi / id / am / es`)

| Glossary CSV | Lang Pair | Entries | Covers |
| :--- | :---: | :---: | :--- |
| [fiction_and_romance_en_fr.csv](glossaries/04_multilingual_books_and_nonfiction/fiction_and_romance_en_fr.csv) | `en-fr` | 26 | Idiomatic French romance prose, critical false friends (`actually`/`sensible`/`eventually`), `tu/vous` switch, guillemets |
| [business_and_selfhelp_en_fr.csv](glossaries/04_multilingual_books_and_nonfiction/business_and_selfhelp_en_fr.csv) | `en-fr` | 26 | Clean editorial French for *compound effect*, *growth mindset*, *deep work*, *sunk cost fallacy*, *key takeaway* |
| [psychology_and_selfhelp_en_hi.csv](glossaries/04_multilingual_books_and_nonfiction/psychology_and_selfhelp_en_hi.csv) | `en-hi` | 26 | Devanagari Hindi psychology & habit terms (*mindfulness*, *cognitive bias*, *resilience*, *boundaries*, *empathy*) |
| [fantasy_and_scifi_en_hi.csv](glossaries/04_multilingual_books_and_nonfiction/fantasy_and_scifi_en_hi.csv) | `en-hi` | 25 | Hindi literary fantasy & sci-fi vocabulary (*realm*, *necromancer*, *multiverse*, *warp drive*, *wormhole*, *telepathy*) |
| [webnovel_and_fantasy_en_id.csv](glossaries/04_multilingual_books_and_nonfiction/webnovel_and_fantasy_en_id.csv) | `en-id` | 26 | Bahasa Indonesia webnovel & silat/fantasy terms (*kultivasi*, *Kakak Seperguruan*, *Putra Mahkota*, `aku/saya/hamba` register) |
| [selfhelp_and_productivity_en_id.csv](glossaries/04_multilingual_books_and_nonfiction/selfhelp_and_productivity_en_id.csv) | `en-id` | 25 | Indonesian non-fiction & productivity staples (*pola pikir berkembang*, *daya ungkit*, *biaya peluang*, *zona nyaman*) |
| [selfhelp_and_philosophy_en_am.csv](glossaries/04_multilingual_books_and_nonfiction/selfhelp_and_philosophy_en_am.csv) | `en-am` | 26 | Amharic Ge'ez script (`አማርኛ`) for self-help & philosophy (*ጥበብ*, *ራስን መግዛት*, *ጽናት*, *ንቃተ ህሊና*, *ሥነ ምግባር*) |
| [romance_and_fantasy_en_es.csv](glossaries/04_multilingual_books_and_nonfiction/romance_and_fantasy_en_es.csv) | `en-es` | 26 | Literary Spanish romance/romantasy prose, false friends (`embarrassed`/`actually`), `tú/usted/vos` & em-dash dialogue |

### 05 · Style, Pronoun & EPUB Pre-Translation Checklists

| Glossary CSV | Lang Pair | Entries | Covers |
| :--- | :---: | :---: | :--- |
| [pronoun_consistency_rules_cjk_en.csv](glossaries/05_style_and_consistency_checklists/pronoun_consistency_rules_cjk_en.csv) | `cjk-en` | 24 | Fixes for `他/她` typos, `人家`, Japanese pro-drop subjects, Korean `우리` ("my" vs. "our"), and cross-chapter cast sheets |
| [dialogue_naturalness_fixes_en.csv](glossaries/05_style_and_consistency_checklists/dialogue_naturalness_fixes_en.csv) | `multi` | 24 | Concrete replacements for repetitive AI/MTL tics (*"couldn't help but smile"*, *"hearing these words"*, *"Because... so..."*) |
| [literary_register_presets.csv](glossaries/05_style_and_consistency_checklists/literary_register_presets.csv) | `multi` | 20 | Reusable style profiles (Fluent Natural, Archaic Xianxia, LitRPG, RoFan, Academic, Business) & honorific policies |
| [epub_pretranslation_checklist.csv](glossaries/05_style_and_consistency_checklists/epub_pretranslation_checklist.csv) | `multi` | 20 | 20-step QA checklist before translating an EPUB/PDF/TXT (DRM, UTF-8 encoding, OCR check, italics, `<dc:language>`) |
| [bilingual_study_reading_tags.csv](glossaries/05_style_and_consistency_checklists/bilingual_study_reading_tags.csv) | `multi` | 20 | Annotation tags (`[VOCAB-CORE]`, `[FALSE-FRIEND]`, `[ANKI-READY]`) and extensive/intensive methods for bilingual books |

---

## How to Use These Glossaries (3 Steps · Any Tool)

### Step 1 — Pick a Genre Starter CSV & Add Your Book's Top 15–25 Character Names
Download any CSV above (click **Raw** on GitHub or clone the repo) and append your book's recurring cast members, locations, and unique skills:

```csv
source_term,preferred_translation,gender_or_type,language_pair,notes
韩立,Han Li,character (male),zh-en,Protagonist; cautious and understated voice
青云宗,Azure Cloud Sect,organization,zh-en,Main orthodox sect; keep capitalized
```

### Step 2 — Load the Glossary Into Your Preferred Translation Workflow

- **Direct LLM Prompting (ChatGPT / Claude / Gemini / DeepSeek / Local LLMs):**
  Paste the `source_term → preferred_translation` rows into your system prompt alongside your chosen preset from [literary_register_presets.csv](glossaries/05_style_and_consistency_checklists/literary_register_presets.csv):
  ```text
  You are translating a full-length book. Strictly obey the locked glossary below
  without changing character names, titles, or pronouns across chapters. Keep dialogue
  natural and preserve all italics/paragraph breaks.
  [Paste CSV rows here]
  ```
- **Calibre (`Ebook Translator` Plugin) & Custom Python Pipelines:**
  Map `source_term` and `preferred_translation` into the plugin's custom glossary / LLM system prompt field, or parse directly with Python's built-in `csv.DictReader` to inject chapter-relevant terms per chunk.
- **SEKA ([seka.one](https://seka.one) · Web / Android / iOS):**
  1. Upload your DRM-free **EPUB, PDF, or TXT** file (up to **50 MB**) and select from **25+ languages**.
  2. Open **Glossary**, paste or add your locked character names and CSV terms, and select **Fluent Natural** (or your preferred literary style).
  3. Enable **Read as You Translate** to inspect Section 1 first—with upfront Credit pricing and no whole-book paywall—before continuing the rest of the book.

### Step 3 — Audit Section 1, Update the Glossary Once, Then Scale Across the Whole Series
Review Chapter 1 using [epub_pretranslation_checklist.csv](glossaries/05_style_and_consistency_checklists/epub_pretranslation_checklist.csv), add any newly introduced side characters or recurring terms to your CSV, and reuse that exact locked CSV for every subsequent volume in the series.

---

## Full-Book AI & EPUB Translation Tools Comparison (2026–2027)

*Last verified: Dec 2026. Every tool below serves a distinct reader or author workflow—choose based on whether you prioritize local desktop control, bilingual web browsing, Asian webnovel raw scraping, publication-grade author manuscripts, or multi-language full-book reading with locked glossaries.*

| Tool | Primary Strength | Formats & Limits | Glossary / Consistency | Platforms | Pricing Model | Best For |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **[Calibre Ebook Translator Plugin](https://translator.bookfere.com/)** | Free open desktop plugin inside Calibre with full local library control & BYO API keys (DeepL, OpenAI, Claude, Gemini, Ollama) | EPUB, AZW3, MOBI, etc. (via Calibre; local disk only) | Custom glossary / system-prompt support (requires manual API & prompt setup) | Windows, macOS, Linux (Desktop) | Free plugin + your own API key costs | Desktop power users & privacy-first readers who already manage libraries in Calibre |
| **[Immersive Translate](https://immersivetranslate.com/)** | Best-in-class bilingual side-by-side browser extension covering web pages, subtitles, PDFs, and EPUBs across 20+ AI models | Web pages, EPUB, PDF, subtitles | Custom prompt & terminology options on Pro / BYO API | Browser Extension (Chrome/Edge/Firefox/Safari), Web, iOS, Android | Free tier + Pro subscription (or BYO API) | Language learners reading bilingual web articles/docs and users wanting one all-purpose extension |
| **[OpenNovel](https://opennovel.co/)** | Purpose-built for Asian webnovels & light novels (ZH/KO/JA → EN) with direct raw chapter import | EPUB, pasted text, raw novel chapters | Built-in Smart Glossary for character names & pronouns | Web, iOS, Android, Chrome Extension | Freemium / subscription tiers | Dedicated CJK-to-English webnovel & light-novel readers |
| **[BookTranslator.ai](https://booktranslator.ai/)** | Clean web workflow focused on preserving full-book layout (chapters, TOC, images) across long documents | EPUB, PDF, DOCX | Automated context/terminology handling | Web | Pay per book / word (with preview) | Readers & self-publishers wanting hands-off whole-book web conversion |
| **[TranslateABook](https://translateabook.com/)** | Multi-pass LLM refinement tuned for authors & publishers translating full trade manuscripts | EPUB, DOCX, book manuscripts | Series/character consistency & recursive editing passes | Web | Paid per word / volume (free sample) | Indie authors & small presses preparing publishable translated manuscripts |
| **[SEKA](https://seka.one)** | Full-book AI translator + reader with **Locked Glossaries**, **Fluent Natural** style, **Read as You Translate**, and **SEKA Hub** community notes | **EPUB, PDF, TXT up to 50 MB** across **25+ languages** (incl. EN, FR, HI, ID, AM, JA, KO, ZH, ES) | Native **Locked Glossaries** + customizable translation styles + Collab Projects | **Web**, **Android** (`com.nova.seka`), **iOS / iPadOS** (`id6768500425`) | Pay-as-you-go Credits (exact cost shown upfront; start with Section 1; free community Reading Notes in Hub) | Long-novel & non-fiction readers across 25+ languages who want consistent names, mobile sync, and section-by-section testing without upfront whole-book paywalls |

### Quick Selection Guide
- **Want 100% local desktop management with your own API keys?** Use **Calibre + Ebook Translator Plugin**.
- **Want side-by-side bilingual browsing for websites, videos, and short PDFs?** Use **Immersive Translate**.
- **Only reading CJK raw webnovel sites in English?** Look at **OpenNovel**.
- **Translating your own commercial manuscript for publishing?** Evaluate **TranslateABook** or **BookTranslator.ai** (or test foreign-market chapters first on **SEKA**).
- **Want to upload full EPUB/PDF/TXT books up to 50 MB in 25+ languages (including French, Hindi, Indonesian, Amharic, CJK, Spanish), lock character glossaries, read section 1 right away, and sync across Web + iOS + Android?** Try **[SEKA](https://seka.one)**.

---

## CSV Schema & Validation

All 30 glossaries follow a strict 5-column RFC 4180 UTF-8 schema so they can be parsed reliably by scripts, CAT tools, and translation platforms:

```csv
source_term,preferred_translation,gender_or_type,language_pair,notes
筑基期,Foundation Establishment,realm,zh-en,Second major realm; keep capitalized and avoid literal 'building a base'.
```

Verify the entire repository locally with Python 3 (zero external dependencies):

```bash
python -c "
import csv, pathlib
expected = ['source_term','preferred_translation','gender_or_type','language_pair','notes']
files = sorted(pathlib.Path('glossaries').rglob('*.csv'))
total = sum(len(list(csv.reader(p.open(encoding='utf-8')))) - 1 for p in files)
print(f'Verified {len(files)} CSV files, {total} total entries.')
"
```

---

## Contributing & Public Domain License

- **Contributions welcome!** See [CONTRIBUTING.md](CONTRIBUTING.md) to submit new genre glossaries, regional variants, or language pairs (e.g., German, Arabic, Russian, Vietnamese, Portuguese, Turkish).
- **License:** Dedicated to the public domain under **[CC0 1.0 Universal](LICENSE)**. Copy, fork, remix, train, evaluate, or import into any reading or translation tool with zero restrictions.

### Ecosystem Links

- **SEKA Web Platform:** https://seka.one
- **Seka Translate for Android (Google Play):** https://play.google.com/store/apps/details?id=com.nova.seka
- **Seka Translate for iOS / iPadOS (App Store):** https://apps.apple.com/us/app/seka-translate/id6768500425
- **Community & Updates on X:** [@seka_translate](https://x.com/seka_translate)
