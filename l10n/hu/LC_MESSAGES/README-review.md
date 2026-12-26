# Hungarian translation review draft (2026-12-26)

**AI-assisted working draft — not an upstream submission, not human approved, not a production firmware release.** SeedSigner requires volunteer translations/review through Transifex; please do not submit this branch to the upstream repository as-is. The Hungarian volunteer reviewer should check each proposed string in context, make the final choices in Transifex, and export a clean official-format `messages.po`. Existing translator credits and original source references are retained.

- `messages.po`: 350 original singular/plural msgids (352 gettext translation values); 205 proposals differ from upstream blob `2af346b6089c323fc1062e87f06ca51daac3398f`. Unchanged messages reviewed for basic consistency.
- `messages-v0.8.8-ui-review.po`: above plus 48 literal source strings missing from the current Hungarian catalog, and 3 custom UI labels (Power, Camera, Dice); 403 gettext values. This is a separate experimental catalog for the local UI prototype. Do not mix the supplemental keys into the official Transifex export.
- `review.tsv`: original English, previous Hungarian, proposed Hungarian for the 205 modified entries.
- `supplement.tsv`: the 51 new local review translations.
- `Hungarian-UI-review-preview.png`: programmatic menu render using the actual prototype renderer, with a fictional demo fingerprint. Not photos of a physical device.

Validation: all named/positional format placeholders and double percent escapes preserved; plural entries compile and load via Python gettext; Hungarian character coverage tested using the release's OpenSans Regular and SemiBold fonts; 21 literal warning headlines fit the release's 224px text area at 17px. The five main menu routes and sample submenu selections rendered and passed in a mocked GPIO/display harness. Full screenshot regression across all firmware flows, physical-device testing, dynamic text overflow, native Hungarian volunteer review and maintainer acceptance remain pending.

Crypto, signing logic, BIP39 English wordlist and security settings are not changed. No modified firmware binary is distributed here.
