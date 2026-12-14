# Dhivehi orthography: the standard this repository enforces

This guide states which Dhivehi spellings are treated as correct, where each decision
comes from, and which rules a machine may apply on its own versus only report. The
code is in `dhivehi_rules/` and the data in `rules/`; book citations are in
`../SOURCES.md`.

## 1. The authority

The standard is the Dhivehi Academy's (ދިވެހިބަހުގެ އެކެޑަމީ, DBA):

| Topic | Book | Machine form |
|---|---|---|
| Dotted letters (thikijehi) | ތާނައިގައި ހުރި ނުކުތާޖެހި އަކުރުތައް ބޭނުންކުރާނެ ހަމަ, 2024 | `rules/dba_thikijehi_rules.json`, `dba_rules.check`, `dba_fix.fix` |
| Word division | ލަފުޒު ވަކިކޮށް ލިޔުމުގެ ގަވާއިދު, 2024 (supersedes the 2013 edition) | `dba_rules.check`, `dba_fix.fix` |
| Latin romanisation | official rules of 23 May 1977 | `thaana_latin.romanise` |
| Month names | Gazette announcement, 13 August 2013 | `rules/calendar.json` |
| Vocabulary | Radheef, the Academy's dictionary | `lexicon/radheef*.{jsonl,txt}` |

Where the corpus of real human writing (news, speeches, parliament sittings;
`lexicon/corpus_vocab.tsv`) disagrees with a mechanical check, see section 6.

## 2. Dotted letters: the default is plain

The 2024 rules minimise thikijehi. Write the plain letter unless the word falls in a
protected category.

**Always reduce** (rule 5, the substitution table): ޘ→ސ, ޛ→ޒ, ޟ→ޒ, ޡ→ޒ, ޥ→ވ, ޜ→ޝ. The
book's own pairs: ހާދިސާ, ބަހުސް, ސާނަވީ, އިޒުނަ, މުއައްޒިނު, އިންޒާރު, ހާޒިރީ, މާޒީ, އުސްތާޒު,
ނާޒިރު, ވަޒީފާ, މަޒުލޫމު, ވަލީދު, ވަހުމު, ވަޙީދު (a name, so its ޙ stays), ޑިވިޝަން and
ޓެލެވިޒަން (`rule_5_examples` in the JSON).

The table gives ޜ two letters, "ޒ / ޝ" (book p. 10, rule 5). ޝ is the default, for the
English "-sion"/"zh" sound: ޑިވިޝަން, ވިޝަން, ޓްރެޝަރީ. The one word the book writes with ޒ,
ޓެލެވިޒަން, keeps ޒ (it is also the Radheef headword). Corpus: ޑިވިޝަން 1,553 against
ޑިވިޒަން 106; ވިޝަން 686 against ވިޒަން 19; ޓެލެވިޒަން 471 against ޓެލެވިޝަން 65.

**Reduce in ordinary words** (rule 9, Radheef prefers the plain form): ޙ→ހ, ޞ→ސ, ޠ→ތ,
ޢ→އ, ޤ→ގ. Examples: ގައުމު not ޤައުމު, އުސޫލު not އުޞޫލު, އަސްލު not އަޞްލު,
ހަގީގަތް not ޙަޤީޤަތް, ގަވާއިދު, ހާސިލު, މަގުސަދު, ތަހުގީގު.

**Never drop** (rule 3): ޚ, ޣ, ޝ are Dhivehi sounds now: ޚަބަރު, ޚިޔާލު, މަޣުރިބު, މަޝްހޫރު.

**Keep the dots** in these cases (rules 1, 4, 6, 10):

- Homographs, where the dots decide the meaning: ޢަމަލު (deed) vs އަމަލު (intoxicant),
  ޚަބަރު (news) vs ހަބަރު, ވަޞީލަތް vs ވަސީލަތް, ޤާޟީ vs ޣާޒީ, plus the curated list in
  `homographs_keep_dots`. Derived forms keep the dots too: ޢަމަލީ, ޢަމަލުކުރުން.
- Hijri month names (`rules/calendar.json`).
- Arabic personal names in official text: ޢަބްދުއްރަޙުމާން, ޤާސިމް, ނާޡިމް.
- Arabic titles and positions: ޤާޟީ, ޢާމިލު, މުޙާމީ, ވަލީއަޙުދު.
- The names of Allah, Quran, hadith and salawat terms, and religious phrases, exactly as
  written: ޞައްލަﷲ ޢަލައިހި ޥަސައްލަމް.
- Titles written in Arabic form before names: އަލްފާޟިލް, އަލްފާޟިލާ. The name of Allah is
  written with the ligature ﷲ (މާތްﷲ), never spelled out.

**Don't add dots** (rule 8): ވަސީލަތް ("means", a Radheef word) is never written ވަޞީލަތް; that
spelling is a different word.

**Dotting stays allowed** (rule 7): plain letters are correct and preferred for a fully
naturalised word, even where Radheef lists it plain, but a writer who chooses to dot it has
the right to.

**Sukun on ޢ, ޣ, އ** (rule 11, given as further information): where an Arabic word has a sukun
on ޢ, ޣ or a hamza, or a foreign word ends in an alif-sukun or thaa-sukun sound, Thaana writes
ު instead of a sukun, since a Dhivehi sukun there would be read differently: މުއުމިނު,
މަޣުފިރަތު, މަޢުރިފާ, ނޯތު, ހެލްތު, އެލިޒަބަތު.

Treat thikijehi beyond the book's named examples as soft. The older Radheef predates the
2024 rules (it lists ޤައުމު dotted), and the Academy's own 2024 books still write some
words dotted (ޤާނޫނު, ޚާއްޞަ, ޤައުމީ). This is why the checker reports thikijehi as warnings
and why the fixer reduces a dotted word only on evidence (section 4).

## 3. Word division (2024)

Rule ids in `dba_rules.check` cite the section of the 2024 book. Every section of the book,
with its examples, is in `rules/dba_word_division_rules.json`; the ones a machine checks are:

| Rule id | Section | Rule | Example |
|---|---|---|---|
| `5n_ordinal_split` | §5(ނ) | ވަނަ after a number (digits or words) is joined | 2021ވަނަ, not 2021 ވަނަ |
| `6sh_particle_joined` | §6(ށ) | these particles always stand apart: ވެސް, ނަމަވެސް, ނަމަ, ފަދަ, ޓަކައި, ފިޔަވައި, މެނުވީ, ކަހަލަ, ނުވަތަ, އެކަމަކު, and އެކު after the comitative -އާ / -އާއި | އަހަރު ވެސް, not އަހަރުވެސް; ވާ ނަމަ; ކަމާ އެކު |
| `6n_particle_split` | §6(ނ),(ރ) | plural and question particles are joined: ތައް, ތަކެއް, ތަކުގެ, ތަކަށް, ތަކުން, ހެއްޔެވެ, ތޯ | ދޮރުތައް |
| `6n_case_suffix` (fixer) | §6(ނ) | a case suffix is joined to its noun | ގާނޫނުގެ |
| `6b_negation_split` | §6(ބ) | negation prefixes ނު, ބަދު are joined | |
| `1k_reduplication_split` | §1(ކ), §2(ނ), §3(ށ) | a word repeated for plurality or intensity is one word, when the joined form is attested | |
| `7h_space_before_stop`, `7h_no_space_after_stop` | §7(ހ) | no space before a full stop; one space after it | ދިޔައީމެވެ. |
| `7n_padded_bracket` | §7(ނ) | no space inside brackets | |
| `7b_spaced_slash` | §7(ބ) | no space around a slash between Thaana words | |
| `7lh_dotted_atoll_code` | §7(ޅ) | a two-letter atoll code has no stop between its letters | ހދ. ހަނިމާދޫ, not ހ.ދ. ހަނިމާދޫ |

The rest of the book is for writers, not the checker, because each rule needs to know the part
of speech or the meaning:

| Section | Written | Rule | Examples from the book |
|---|---|---|---|
| §1(ހ), (ބ), (ވ) | apart | nouns, abstract nouns and verbal nouns stand apart from the word before | ހުނަރުވެރިކަން, އޭނާގެ ލިޔުން |
| §1(ށ) | joined | a compound noun naming one thing | މަސްހުނި, މޭބިސްކުރަނޑި, ފޭރުގަސް, ކަށިމާ |
| §1(ނ) | general rules | a name of several words is divided like a sentence | ދިވެހިރާއްޖޭގެ ތަޢުލީމު ކުރިއަރުވާ މަރުކަޒު |
| §1(ރ) | as pronounced | an Arabic name is never split inside an Arabic word | ކުއްލިއްޔަތުއްދިރާސާތިލްއިސްލާމިއްޔާ, ޢަބްދުއްރަޙްމާނު |
| §1(ޅ) | apart | demonstratives މި, އެ, ތިޔަ, before and after; but އެބައިމީހުން is one word | މި ފޮތް, އެ ތަކެތި, މި ފަދަ |
| §1(އ) | joined | echo words | ތަނެއްދޮރެއް, ލަކުޑިފަކުޑި, އަޑެއްބަޑެއް |
| §2(ހ) | apart | a verb in any tense | |
| §2(ށ) | joined | verb-forming ވުން, ލުން, ކުރުން, ވެރުން, in every form, also with ނު or އެއް + ނު inside | ވުޟޫކުރުން, ވޯޓުލި, ފެންނުވެރުން, ނަމާދެއްނުކުރެއެވެ |
| §3(ހ) | apart | adjectives | |
| §3(ނ) | joined | a word with its negative or its opposite | ވާނުވާ, އުޅޭނޫޅޭ, ފިނިހޫނު, ދޮންކަޅު |
| §4 | joined | adverb endings މުން, ގެން, ފައި, ކޮށް | ރީތިކޮށް, ސަމާލުވެގެން |
| §5(ހ), (ށ) | apart | a number and its noun; each number word (އެއް ހާސް, ދެ ހާސް; Radheef lists ފަސްސަތޭކަ joined, the 2024 rule writes it apart; 80 is އަށްޑިހަ, not އައްޑިހަ (house choice: Radheef lists both; the checker rewrites އައްޑިހަ and ދުވިސައްތަ to އަށްޑިހަ and ދުއިސައްތަ); single-word numbers such as ދުއިސައްތަ, ހާހާ, ފަސްދޮޅަސް stay whole) | ފަސް ސަތޭކަ ރުފިޔާ, ނަވާރަ ހާސް ހަތް ސަތޭކަ |
| §6(ހ) | joined | attaching particles އަށް, އިން, އާ, އާއި, އެއް, އެވެ, އަކީ, އަކު, އީ | ގެއަށް, ކުޑަފަރީއަކީ |
| §6(ށ) | apart | also އަދި, ދެން, އިރު, ހެން, ނޫން, ނޫނީ, ފަހެ, ދެންފަހެ, ދަންނައެ, މާތުރަ; but އެހެންނަމަވެސް and އަދިވެސް are one word | ދިޔަ އިރު, ދޫނި ހެން |
| §6(ނ) | joined | plurals with ތައް, މެން, ފަހަރު | ދޯނިފަހަރު, މަންމަމެން |
| §6(ރ) | joined | question particles ހޭ, ހެއްޔޭ, ތަ, ތޯ | ކިހިނެއްތަ |
| §6(ބ) | joined | negation prefixes ނަ, ނު, ނޮ, ނޯ, ނާ, ނޭ, ނީ, ބަދު, ބޭ, ލާ, އަ, ޣައިރު | ނޯންނާނެ, ބޭއިންސާފު, ލާއިންސާނީ |
| §6(ޅ), (ކ), (އ), (ވ) | joined | ގެ, ކޮޅު, ފޮދު, ފުޅު, ގަނޑު | ނީނާގެ, ސައިފޮދު, ދަރިފުޅު, ވިލާގަނޑު |
| §6(މ) | apart | ދޯ, އުތަ, ތާ, އިނގޭ | ބުނި ދޯ؟ |
| §6(ފ) | joined | ކަން, and any attaching particle after it | ދިޔަކަން, މިނިވަންކަމެއް |
| §7(ށ), (ރ) | no space | inside quotation marks; between a bracket and a quotation mark | ''އާނއެކެވެ.'' |
| §7(ޅ) | | an attaching particle joins an abbreviation, a non-attaching one stands apart | އދ.ގެ, އދ. ވެސް |

Ambiguous surface forms are deliberately left alone: ގެ is both the genitive (joined)
and "house" (a word), ކަން both the "-ness" suffix and "matter", އެއް both the indefinite
and the numeral "one". Abbreviations written with stops (އެމް.ޑީ.ޕީ, އދ.ގެ) are correct.
A repeated word whose joined form is not attested (ރައީސް ރައީސް in a transcript) is a
duplicate, not reduplication, and is reported as `~duplicate_word`.

## 4. Auto-fix versus flag only

A fixer that changes correct text does more harm than no fixer. Each rule was audited on
random samples from the corpus before being allowed to correct text automatically.

**Safe to auto-fix** (`dba_fix.fix`):

| Rule | Audit |
|---|---|
| §6(ށ) non-attaching particle glued | 30/30, then 40/40; ނަމަ 40/40 and comitative އެކު 40/40 on random corpus forms |
| §5(ނ) split ordinal | 30/30, then 40/40 |
| §5(ށ) number words written as one: only a count word glued to ސަތޭކަ, ހާސް, ލައްކަ, މިލިއަން or ބިލިއަން (ދެހާސް → ދެ ހާސް, ދެހާސްވަނަ → ދެ ހާސްވަނަ); single-word numbers (ދުއިސައްތަ, ހާހާ, ފަސްދޮޅަސް) are left whole | 75/75: every corpus form it matches (count >= 5) is a number compound |
| §6(ނ) particle split (with މެން excluded, since it is also English "men") | about 29/30, then 40/40 |
| §6(ނ) case suffix apart, only when the joined form occurs at least 20 times in the corpus and the word before is not a determiner or adjective | |
| §7 stop and bracket spacing, Thaana only | 25/25 |
| Thikijehi reduction, only where Radheef or the book has the plain form, or the plain form is in real use (at least 50 corpus occurrences and at least 25% of the dotted form's count) | 36/40 first pass; after fixing Quran terms, ޢަމަލ- derivatives and ވަލީއަޙުދު, 50/50 |

The thikijehi fixer protects ޚ ޣ ޝ, homographs and their derived forms, the sacred and
title prefixes in `KEEP_PREFIXES`, Hijri months, the names of Allah, anything containing ﷲ,
personal names (`rules/protected_names.json`, found by their position after a title or on
a speaker line) and any dotted word next to a title or a protected name. Names are matched
by an inflection-aware stem, so ޢިމްރާނަކީ is protected as ޢިމްރާން.

**Flag only, never auto-fix**:

- §1(ކ) reduplication: about 19/30 correct in audit (typos and Hindi titles look the same).
- §6(ބ) negation: about 6/30 before it was narrowed to ނު and ބަދު (ނޫ is "blue", ބޭ is "Bay"
  in place names, ނާ/ނޭ occur in Hindi titles). Still not auto-fixed.
- §7(ޅ) a dotted atoll code (ހ.ދ.): not audited on real text.
- Thikijehi warnings outside the evidence threshold.
- Register and grammar rules (`rules/register_rules.json`, `rules/grammar_rules.json`): these
  give a suggested form, but a person applies it.

The fixer is idempotent: running it twice changes nothing the second time.

## 5. Romanisation (23 May 1977)

`thaana_latin.romanise` implements the official rules and reproduces all 68 examples in the
booklet (`python -m dhivehi_rules.thaana_latin --test`).

- §1 consonants: ހ h, ށ sh, ނ n, ރ r, ބ b, ޅ lh, ކ k, ވ v, މ m, ފ f, ދ dh, ތ th, ލ l, ގ g, ޏ gn,
  ސ s, ޑ d, ޒ z, ޓ t, ޔ y, ޕ p, ޖ j, ޗ ch.
- §2 Arabic letters: ޞ s', ޟ l', ޠ t', ޡ z', ޥ w, ޘ th', ޙ h', ޚ kh, ޛ dh', ޣ gh, ޤ q. ޝ is written
  sh, as the booklet's own ނިޝާން = nishaan does. ޢ is the vowel with an apostrophe: a'mal.
- §3 vowels: ަ a, ާ aa, ި i, ީ ee, ު u, ޫ oo, ެ e, ޭ ey, ޮ o, ޯ oa; އ + vowel is the vowel alone.
- §4 sukun: final އް → h (meeheh), ން → n (fen), ށް → iy (foiy), ސް → s (gas). Before a consonant,
  އް doubles it (bappa, bayyeh) and ން before މ is m (mamma).
- §5 a bare ނ before a consonant (prenasalisation) is n' (kan'di, an'bu).
- §6 a sentence begins with a capital.

Not automated: capitals for proper nouns (Thaana has no case), §8's rule that English words
keep their English spelling (ޓިކެޓް is "ticket"), and Arabic loans that drop a final vowel.
The 1977 booklet's own Latin text writes ge/gai as separate words; that is 1977 Latin
practice and says nothing about Thaana word division today.

## 6. Writing new Dhivehi: verification rules

These apply to any Dhivehi that was not written by a native speaker, including
machine-written and machine-translated text.

1. **No invented words.** Check every word against Radheef headwords and the corpus
   vocabulary (`lexicon/radheef_headwords.txt`, `lexicon/corpus_vocab.tsv`). A word in neither
   is presumed invented until a native speaker confirms it.
2. **No calques.** A sentence can consist entirely of real words and still be a word-for-word
   translation that no Maldivian would write. A dictionary check cannot catch this; only
   human-written Dhivehi or native review can. Prefer human-written source text.
3. **Loanwords as they sound.** If Dhivehi has no word for a term, write the loanword the way
   it is pronounced (އެލްގޮރިޒަމް). Do not coin a word or translate the parts.
4. **Prefer attested forms.** When writing a phrase yourself, pick forms that occur in the
   corpus. Example: ބައްލަވާލައްވާށެވެ, އެހީތެރިވެދޭނަން, ރޮބޮޓެއް are attested;
   ބަލާލައްވާށެވެ, އެހީތެރިވެދެމެވެ, ރޯބޯޓެއް are not.
5. **The corpus beats the validator on common words.** `thaana.validate` is stricter than real
   usage in places: human text writes ޔުނިވަރސިޓީ (3,904 occurrences) and never ޔުނިވަރްސިޓީ.
   When the validator and the corpus disagree on a common word, follow the corpus.
6. **Check before speech.** No Dhivehi goes to text-to-speech without passing
   `dhivehi_rules.script_gate` (Thaana validity, DBA rules, register, grammar). Pronunciation
   rules for TTS are in `rules/pronunciation.json`; they describe how text is read, not how
   it is written.

## 7. Dates and numbers

Use the official month forms in `rules/calendar.json` (ސެޕްޓެންބަރު, not ސެޕްޓެމްބަރު or
ސެޕްޓެމްބަރ); the common non-standard forms are listed there for recognition only. Number
words, with the standalone and pre-noun forms, are in `rules/numbers.json`.
