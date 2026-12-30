# Changelog

What changed in each release of nabu-data: datasets added, datasets
rebuilt (old rows → new rows), and recipe changes. Row counts are the
manifests' own (`nabu.counts.rows`). Every dataset manifest carries its
recipe; a recipe label that changes (`lemma-frequencies v2 → v3`) means
the table was derived under a different rule, explained here.

## Unreleased

### Recipe changes

- `mul/lemma-frequencies` (recipe v3) and `mul/reflex-chains` (recipe
  v3). A hand-annotated sentence held in several sources counts once,
  under the copy of the highest-ranked source. Until now, where that copy
  sat in a non-commercial source the sentence was left out of both
  tables altogether, although an openly licensed copy is held; the Open
  Scriptures Hebrew Bible, GLAUx and the DCS lost most of their
  attestations this way. The counted copy is now the highest-ranked copy
  the table may publish, from that copy's own annotation; each manifest's
  `nabu.eval` states the attestations restored per language. Reflex-chains
  v2 was the count-once recipe of 2026-12-13, which shipped under the
  label v1.
- `mul/language-curve` (recipe v2) and `mul/lemma-frequencies` (the v3
  above) publish one code per language: spellings of one language (`eng` and `en`, `la`
  and `lat`) are summed under the lect registry's code, and `nabu.eval`
  lists each spelling folded.
- `mul/document-dates` (recipe v2) adds a `Date_Class` column:
  `composition`, `artifact` or `edition` (the year of a printed edition,
  which dates the print, not the text).
- Every dataset's `languages.csv` names each language code its tables
  use, not only the dataset's own code (`mul`).
- The lemma table's description names the languages the built file
  carries, generated from it.

### Repository

- The dataset table's Published dates come from each dataset's own first
  commit; thirteen had been dated from an earlier dataset with a similar
  manifest.
- `xct/actib-anchors`: the shard `anchors/I1KG9229.csv` is removed. The
  re-derivation of v1.3.0 produced no anchors in that volume and left
  the file behind, outside the manifest; the manifest's count (458,969
  anchors + 2,176 divergences = 461,145) never included it.
- The README states the licence of every dataset (15 CC BY 4.0, 18 CC
  BY-SA 4.0) with the share-alike sources, how language codes are
  formed, and the four places Nabu reads the published files back.
- The dataset READMEs of lect-assignments, place-refs and document-dates
  no longer quote row figures that had fallen behind their files.

### Since v1.4.0, already on main

- `mul/lemma-frequencies` 513,102 → 863,360 rows (recipe v1 → v2) and
  `mul/reflex-chains` 1,226,690 → 2,490,739 rows (recipe text changed,
  label unchanged): shared sentences counted once; per-language totals
  fell (the manifests list what the rule removed per language).
- `egy/unikemet-signs` rebuilt from Unikemet 18.0.
- The Zenodo deposit is typed as a dataset; the contribution policy
  (read-only publication) is stated.

## v1.4.0 — 2026-10-17

The frequency-and-diachrony release.

- Added: `mul/lemma-frequencies` (513,102), `mul/language-curve`
  (1,067), `mul/dictionary-crossrefs` (158,578), `mul/reflex-chains`
  (1,226,690), `grc/form-lemma` (792,433), `hbo/form-lemma` (120,458),
  `non/form-lemma` (335,119), `sga/form-lemma` (15,910).
- Rebuilt: `egy/hiero-frequency` 8,266 → 9,059 (recipe v1 → v2),
  `mul/char-postings` 129,803 → 177,976, `mul/document-dates` 769,196 →
  830,658, `mul/kind-classifications` 730,333 → 735,589,
  `mul/lect-assignments` 363,749 → 570,873, `mul/place-refs` 969,930 →
  970,192, `mul/places-lpf` 14,619 → 14,624, `mul/script-dossiers` 76 →
  81, `san/form-lemma` 527,364 → 532,529.
- Counting rule: the manifests' row count stopped including the
  `languages.csv` row, so most other datasets read one row fewer with
  unchanged data.

## v1.3.0 — 2026-09-19

The kind axis and cuneiform senses.

- Added: `mul/kind-classifications` (730,333), `mul/cuneiform-senses`
  (4,329), `egy/hiero-frequency` (8,266).
- Rebuilt: `mul/char-postings` 38,398 → 129,803, `mul/document-dates`
  703,378 → 769,196, `mul/lect-assignments` 482,288 → 363,749,
  `grc/meter` 33,281 → 33,243, `xct/actib-anchors` 463,547 → 461,146.

## v1.2.0 — 2026-08-31

The curated dossier overlays.

- Added: `mul/language-dossiers` (2,443), `mul/script-dossiers` (76).

## v1.1.0 — 2026-08-11

The corpus layers.

- Added: `mul/lect-assignments` (482,288), `mul/document-dates`
  (703,378), `mul/place-refs` (969,930), `mul/places-lpf` (14,619),
  `mul/char-postings` (38,398), `sux/sign-table` (3,304),
  `egy/unikemet-signs` (5,068), `roa-opt/cantigas` (39,336).

## v1.0.0 — 2026-08-01

The first tagged release, twelve datasets: `san/form-lemma` (527,364),
`xct/wylie-fold` (96), `xct/verb-lemma` (3,890), `xct/segmentation`
(319,163), `xct/actib-anchors` (463,547), `zho/hani-fold` (6,528),
`jpn/aozora-gaiji` (827), `jpn/kyujitai-fold` (744),
`lat/sabellic-loans` (86), `lzh/kanripo-gaiji` (990), `grc/meter`
(33,281), `sux/value-signs` (23,096).
