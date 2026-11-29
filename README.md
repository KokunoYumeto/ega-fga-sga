# EGA, FGA and SGA: editions and translations

An index of the editions and translations of Alexander Grothendieck's *Éléments de géométrie algébrique* (EGA),
*Fondements de la géométrie algébrique* (FGA) and *Séminaire de géométrie algébrique du Bois Marie* (SGA) made in this
project: French transcriptions, and translations into English, Spanish, Brazilian Portuguese, Vietnamese, Korean and
Simplified Chinese, each with PDF readers and LaTeX sources.

Each edition has its own repository. The tables below say what each one contains, how complete it is, and where its
PDF is.

## Website

The website <https://kokunoyumeto.github.io/ega-fga-sga/> presents the text of the FGA and SGA editions held here, in
French, English and Spanish: FGA in all three languages; in French SGA 5, SGA 6 and SGA 7 (tomes I and II); in
English SGA 1, SGA 2, SGA 3, SGA 4, SGA 4½, SGA 5, SGA 6 and SGA 7; in Spanish SGA 1, SGA 4½ and SGA 7. The French
SGA 3 pages credit and link the edition by Philippe Gille and Patrick Polo. Each exposé has its own page with the printed page numbers, links
between the numbered statements and a search; machine-readable indexes of the statements and references (CSV and
JSON) are linked from the home page. Volumes and languages not yet on the website have pages that say so and link to
the editions that exist. The website is built from the editions' sources and published from this repository with
GitHub Pages (`.github/workflows/pages.yml`). It was rebuilt on 28 November 2026 from the current sources of every edition (the French SGA from [sga-fr](https://github.com/KokunoYumeto/sga-fr)): the French SGA 5 and SGA 6 now as checked page by page against the printed volumes, the French FGA as read in full against the scans on 18–19 November 2026, and the status line of each page names the models that made and checked its text, each with its effort setting. The same day the French EGA IV joined it, first to third parts (chapter 0, §§ 14–23, and chapter IV, §§ 1–15), from the edition checked page by page against the printed volumes on 1–5 November 2026 ([ega-fr](https://github.com/KokunoYumeto/ega-fr)), each statement at its printed number. Then the rest of EGA: in French EGA I–III and EGA IV, fourth part, with the three lists of errata and addenda, and the English and Spanish translations of chapters 0–IV with the errata ([ega-en](https://github.com/KokunoYumeto/ega-en), [ega-fga-es](https://github.com/KokunoYumeto/ega-fga-es)), so that every section of chapters 0–IV is on the site in French, English and Spanish. In these texts a place in Bourbaki (« Bourbaki, Alg. comm., chap. II, § 2, no 1 ») is shown as a citation, no longer as a link into our own pages; the English EGA III § 7 and the English third list of errata are now complete on the site. A statement that the Stacks project cites now says so: a line under it names the citing Stacks tags, with links to them in the [Stacks project reader](https://kokunoyumeto.github.io/stacks-reader/) and to their official pages. References from one statement to another now reach the statement itself far more often (92 % of them, from 83 %): in the English SGA 3, SGA 4 and SGA 5 the statements' own labels and heads are now link targets, and in the EGA errata lists a number that is not one of the list's entries leads to its place in the chapter. In FGA the statements have their numbers again in all three languages (the conversion had dropped them: "THÉORÈME (théorème de finitude)" for "THÉORÈME 1 (théorème de finitude)"), each statement can be linked to, and a reference such as "théorème 4" now leads to Théorème 4 itself, no longer to section 4. The English SGA 3 no longer prints a stray "0." before its section and statement numbers (Exposé XIII's section 1 and Theorem 3.1 had read "0.1." and "Theorem 0.3.1"); statements and equations whose numbers the conversion could not see now have anchors (in the English SGA 2, 3, 4 and 5 and in SGA 7), so that 95 % of the references from one statement to another reach it; and a "§ 7" in EGA leads to section 7. Each anchor now occurs once on its page (a new check of the build sees to it), so a link to a statement lands on that statement. Three volumes are new on the site: the French SGA 4½ in Daniel Miller's LaTeX typesetting, taken over unchanged and credited to him while our own check against the 1977 print goes on; the Spanish SGA 5, with the corrections of the page-by-page check of the French carried over; and the Spanish SGA 6, with part of them (those that touch the translated prose are still to be made). Every formula on the 494 text pages now typesets without an error. The Spanish SGA 3 is new on the site, the text of the 1970 printing in three tomes (sga-es release r26), and the English SGA 4 no longer reproduces the editorial notes ("N.D.E.") of the French LaTeX edition it was translated from. The French SGA 4 is new on the site: the French LaTeX edition distributed by Fabrice Orgogozo, credited, with the corrections of our check against the scans, as the reading text without its editorial notes. References to SGA 3's exposés VI_A, VI_B, VII_A and VII_B now reach them also where the page sets the letter as a subscript. The Spanish SGA 3's 229 diagrams are now drawn (until now its pages showed them as LaTeX source), and so are the six of the English SGA 4 and SGA 6 that had not compiled. Les Dérivateurs is new on the site, in French and in English: Grothendieck's text as deciphered by M. Künzer, J. Malgoire and G. Maltsiniotis in their electronic edition (credited and linked; their notes, prefaces and page furniture are not reproduced), and its AI translation, with each chapter on its own page and each numbered statement and each page of the manuscript at its own address. The Spanish SGA 5's statements now have their anchors, so references to them land on the statement. The Esquisse d'un programme (1984, Montpellier archive, cote 119) is new on the site in French and in English: the reading text of our edition of the typescript, each page linked to its scan in the university's viewer. Each page mark of the Esquisse now opens that page's scan in the university's viewer. The Nouveau EGA V (Montpellier archive, cote 25) is new on the site in French and in English: the reading texts of our edition of the typescripts, in the edition's five parts (IV 16, IV 17.15–17.16, IV 20, IV 21 and the letter to Dieudonné), their numbered statements addressable and each page linked to its scan in the university's viewer. Pursuing Stacks (1983; Montpellier archive, cotes 134-2 to 134-8) is new on the site: the reading text of our edition of the typescript, one page per cote, its numbered sections addressable and each page linked to its scan in the university's viewer, with R. Brown's translations of two letters to L. Breen as the appendix. The English SGA 3 on the site is now the text of the 1970 printing alone (sga-en 9c62509). La Longue Marche à travers la théorie de Galois (1981; Montpellier archive, cotes 140-1 to 140-4) is new on the site in French and in English: our diplomatic transcription of the manuscript and its English translation, one page per cote, each of its 1,588 scans marked and linked to the university's viewer, with his deletions, insertions, uncertain readings and margin notes. A new page lists the archive's 178 cotes by the headings of its catalogue, each with its PDF and what we publish of it: the site's pages, our transcription packages and the readers. A link to a scan of the archive, /r/?archive/<cote>#s<n> (for instance /r/?archive/140-2#s131), opens the page and the mark that hold that scan, or the cote's row in that table. Twenty-seven more cotes now have a page (1, 4-9, 15, 16, 44, 47, 54, 100, 120, 136, 141-152): our transcriptions of the manuscripts from the repository grothendieck-montpellier-archive, 1,639 scans, each from its second pass where it has one (898 of them) and else from its first, every scan linked to the university's viewer.

## How the editions were made

The French texts are AI-transcribed from the original printings. The translations are AI-translated, mostly by
OpenAI Codex models (GPT-5.6 Sol and GPT-6.1 Sol, at reasoning effort ultra), whose work GPT-6 Astra (OpenAI Codex, reasoning effort ultra) checked, corrected and
assembled; parts of the English EGA and the November 2026 revision of the English SGA 3 are by Claude Opus 5.5 at effort max
(Anthropic). Some translations used earlier human translations and typesetting
as references; each repository names the models, the source texts and the human contributions it used.

Errors may remain in every edition. The French EGA is being checked page by page against the printed volumes, and
its corrections are being carried into the English translation.

## EGA: *Éléments de géométrie algébrique*

By Alexander Grothendieck, with the collaboration of Jean Dieudonné; *Publications mathématiques de l'IHÉS* 4, 8,
11, 17, 20, 24, 28 and 32 (1960–1967).

| Language | Repository | Contents | PDF |
|---|---|---|---|
| French | [ega-fr](https://github.com/KokunoYumeto/ega-fr) | Complete: transcription of Chapters 0–IV in a diplomatic edition (the printed text) and a corrected edition, with separate mathematical notes | [corrected](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-11-15/EGA_French_Current_Cumulative_Reader.pdf) · [diplomatic](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-11-15/EGA_French_Diplomatic_Cumulative_Reader.pdf) |
| English | [ega-en](https://github.com/KokunoYumeto/ega-en) | Complete: Introduction, Chapters 0–IV | [PDF](https://github.com/KokunoYumeto/ega-en/blob/main/pdf/EGA_EN.pdf) |
| Spanish | [ega-fga-es](https://github.com/KokunoYumeto/ega-fga-es) | Complete: EGA I–IV, current and diplomatic editions, and one cumulative reader (25 November 2026) | [EGA I–IV](https://github.com/KokunoYumeto/ega-fga-es/releases/download/v2026-11-26-ega-completa/EGA_COMPLETA_CURRENT.pdf) · [all PDFs](https://github.com/KokunoYumeto/ega-fga-es/releases/tag/v2026-11-26-ega-completa) |
| Brazilian Portuguese | [ega-fga-sga-pt-br](https://github.com/KokunoYumeto/ega-fga-sga-pt-br) | EGA complete, I to IV, as one edition: diplomatic (the printed text, without the edition's notes) and corrected, with the mathematical notes (29 November 2026) | [EGA, diplomatic](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-29-ega-edicao-completa/EGA_PTBR_COMPLETO_DIPLOMATIC.pdf) · [EGA, corrected](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-29-ega-edicao-completa/EGA_PTBR_COMPLETO_CURRENT.pdf) · [Notes](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-29-ega-edicao-completa/EGA_PTBR_NOTAS_MATEMATICAS.pdf) · [all files](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/tag/v2026-11-29-ega-edicao-completa) |
| Vietnamese | [ega-fga-sga-vi](https://github.com/KokunoYumeto/ega-fga-sga-vi) | EGA III part 1 (PDF); EGA II and Chapter I of EGA I (LaTeX); single sections of other parts | [EGA III part 1](https://github.com/KokunoYumeto/ega-fga-sga-vi/releases/download/v2026-09-23-preview.2/025_EGA_III1_VI_CURRENT_READER.pdf) |
| Korean | [ega-ko](https://github.com/KokunoYumeto/ega-ko) | EGA I–III complete; of EGA IV part 1, Chapter 0, §§14–23 and Chapter IV, §1 (LaTeX) | [EGA I–III](https://github.com/KokunoYumeto/ega-ko/blob/main/reader/00_EGA_ko_CUMULATIVE_READER.pdf) |
| Chinese (Simplified) | [ega-zh-hans-cn](https://github.com/KokunoYumeto/ega-zh-hans-cn) | EGA I–III complete; of EGA IV part 1, Chapter 0, §§14–23 and Chapter IV, §1 (LaTeX) | [EGA I](https://github.com/KokunoYumeto/ega-zh-hans-cn/blob/main/releases/2026-09-23-ega-i-iii/01_ega1-zh-hans-cn.pdf) · [EGA II](https://github.com/KokunoYumeto/ega-zh-hans-cn/blob/main/releases/2026-09-23-ega-i-iii/04_ega2-zh-hans-cn.pdf) · [EGA III-1](https://github.com/KokunoYumeto/ega-zh-hans-cn/blob/main/releases/2026-09-23-ega-i-iii/07_ega3-1-zh-hans-cn.pdf) · [EGA III-2](https://github.com/KokunoYumeto/ega-zh-hans-cn/blob/main/releases/2026-09-23-ega-i-iii/10_ega3-2-zh-hans-cn.pdf) |

## FGA: *Fondements de la géométrie algébrique*

By Alexander Grothendieck: the Bourbaki seminar exposés 149, 182, 190, 195, 212, 221, 232 and 236 (1957–1962), their
errata and the 1962 comments.

| Language | Repository | Contents | PDF |
|---|---|---|---|
| French | [fga-fr](https://github.com/KokunoYumeto/fga-fr) | Complete transcription, corrected edition | [PDF](https://github.com/KokunoYumeto/fga-fr/releases/download/fga-fr-2026-08-30-r1/fga-fr-canon-errata-0001-0017.pdf) |
| English | [fga-en](https://github.com/KokunoYumeto/fga-en) | Complete | [PDF](https://github.com/KokunoYumeto/fga-en/releases/download/fga-en-2026-08-30-r1/fga-en-canon-errata-0001-0017.pdf) |
| Spanish | [ega-fga-es](https://github.com/KokunoYumeto/ega-fga-es) | Complete | [PDF](https://github.com/KokunoYumeto/ega-fga-es/blob/main/readers/FGA_CURRENT/FGA_ES_CURRENT.pdf) |
| Brazilian Portuguese | [ega-fga-sga-pt-br](https://github.com/KokunoYumeto/ega-fga-sga-pt-br) | Complete, corrected and diplomatic editions | [PDF](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-10-24-fga.1/001_FGA_PTBR_CURRENT.pdf) |
| Vietnamese | [ega-fga-sga-vi](https://github.com/KokunoYumeto/ega-fga-sga-vi) | Complete, corrected and diplomatic editions | [PDF](https://github.com/KokunoYumeto/ega-fga-sga-vi/releases/download/v2026-10-24-fga.1/00_FGA_vi_CURRENT_READER.pdf) |
| Korean | [fga-ko](https://github.com/KokunoYumeto/fga-ko) | Complete | [PDF](https://github.com/KokunoYumeto/fga-ko/releases/download/fga-ko-2026-10-24-r2/00_FGA_ko_CUMULATIVE_READER.pdf) |
| Chinese (Simplified) | [fga-zh-hans-cn](https://github.com/KokunoYumeto/fga-zh-hans-cn) | Complete | [PDF](https://github.com/KokunoYumeto/fga-zh-hans-cn/releases/download/fga-zh-hans-cn-2026-10-24-r3/00_FGA_zh_Hans_CUMULATIVE_READER.pdf) |

## SGA: *Séminaire de géométrie algébrique du Bois Marie*

SGA 1–7 (1960–1969) and SGA 4½ (1977), by Alexander Grothendieck and his collaborators, among them Michel Demazure,
Michael Artin, Jean-Louis Verdier, Pierre Deligne, Luc Illusie and Nicholas Katz.

| Language | Repository | Contents | PDF |
|---|---|---|---|
| French | [sga-fr](https://github.com/KokunoYumeto/sga-fr) | Texts checked page by page against the printed volumes; readers of SGA 4 (reading text), SGA 4½, SGA 5, SGA 6 and SGA 7 I–II in three forms (diplomatic, corrected with apparatus, reading text) | [Readers](https://github.com/KokunoYumeto/sga-fr/releases/tag/v2026-11-14-livres-de-lecture) |
| English | [sga-en](https://github.com/KokunoYumeto/sga-en) | SGA 1–7 and SGA 4½ complete as published (SGA 1 has no Exposé VII; SGA 7 I has Exposés I, II and VI–IX); new readers of SGA 4 (reading text), SGA 4½, SGA 5, SGA 6 and SGA 7 (14 November 2026); cumulative reader with the newest text of every volume (15 November 2026) | [Cumulative PDF](https://github.com/KokunoYumeto/sga-en/releases/download/v2026-11-14-english-edition/00_SGA_EN_CUMULATIVE_LINKED_READER.pdf) · [Readers](https://github.com/KokunoYumeto/sga-en/releases/tag/v2026-11-14-english-edition) |
| Spanish | [sga-es](https://github.com/KokunoYumeto/sga-es) | SGA 1–7 and SGA 4½ complete (13 books); SGA 3 in one edition, the 1970 text (26 November 2026) | [cumulative reader](https://github.com/KokunoYumeto/sga-es/releases/download/v2026-11-15-r25/00_SGA_ES_CUMULATIVE_LINKED_READER.pdf) · [SGA 3](https://github.com/KokunoYumeto/sga-es/releases/tag/v2026-11-26-r26) |
| Brazilian Portuguese | [ega-fga-sga-pt-br](https://github.com/KokunoYumeto/ega-fga-sga-pt-br) | SGA 4½ complete; SGA 3, Exposés VIII and IX, the 1970 text (27 November 2026); SGA 5 complete (15 November 2026) | [SGA 4½](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-09-23-preview.3/01_SGA4half_PTBR_Atual.pdf) · [SGA 3](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-27-sga3-1970.1/SGA3_TOMO_II_VIII_IX_PTBR_1970.pdf) · [SGA 5](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-15-sga5/SGA5_PTBR_ATUAL.pdf) |
| Vietnamese | [ega-fga-sga-vi](https://github.com/KokunoYumeto/ega-fga-sga-vi) | No SGA volume yet | |

## Original texts

- EGA: [Numdam, *Publications mathématiques de l'IHÉS*](https://www.numdam.org/journals/PMIHES/).
- FGA: [Numdam](https://www.numdam.org/) (Séminaire Bourbaki) and the
  [Grothendieck Circle](https://webusers.imj-prg.fr/~leila.schneps/grothendieckcircle/FGA.pdf).

## Rights

This index is dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
Each edition states its own rights; the rights in the original works are not affected.
