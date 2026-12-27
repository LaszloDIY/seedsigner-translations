# Hungarian localization — owner-approved review candidate (2026-12-27)

This is the Hungarian review candidate in the contributor's fork, **not an upstream-approved translation or a request to merge AI-translated strings**. SeedSigner's official volunteer localization workflow is Transifex; an approved export is still needed before upstream submission.

## Review and approval

The native Hungarian contributor reviewed the comparison workbook, individually approving 162 strings and editing 40; 7 were marked as questions and 196 were not individually marked reviewed. After a further AI-assisted terminology and technical QA pass (33 adjustments relative to the workbook's selected text), the contributor explicitly approved the resulting package for GitHub publication on December 27, 2026. This is overall owner approval, not evidence that every string was independently checked one by one. Original translator credits are preserved.

## Files

- `messages.po`: 350 original singular/plural msgids (352 gettext translation values); 188 values differ from the original upstream Hungarian catalog (blob 2af346b6089c323fc1062e87f06ca51daac3398f).
- `messages-v0.8.8-ui-review.po`: the same 352 values plus 53 separate local prototype translations (405 values total). Do not mix the supplemental keys into the official Transifex export.
- `review.tsv`: current English/previous/proposed comparison.
- `supplement.tsv`: current supplemental strings.
- `v1.6-review.tsv` and the rendered UI preview: historical materials from the earlier prototype; not an exact rendering of the current text.
- `ELLENORZES.md`: Hungarian QA change log and proposed resolutions to the seven previously open questions, subsequently covered by the owner's overall approval.

## QA and limitations

All 405 values were reconciled against the source catalogs. Both catalogs were compiled and read back with Python gettext. All format placeholders, plural forms and double-percent escapes were preserved, all translated glyphs were present in OpenSans Regular and SemiBold, and all literal translation calls identified in the local v0.8.8 source were covered. Fifteen direct warning headlines passed a 17 px / 224 px width check. Native and Nested Segwit are distinguished; the requested spelling of QR kód and BIP-39 jelszó is consistent.

Full screen/flow regression, dynamic text overflow, physical device retesting of this revision, and the formal Transifex workflow remain pending. No crypto, signing logic, original BIP39 wordlist, or firmware binary is changed or distributed by this branch.
