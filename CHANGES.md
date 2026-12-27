# Changes since 0.6.2

The full history is in `changelog.md`.

## 0.6.3 (2026-12-28) - beta

- Japanese text in a narrow box no longer breaks in the middle of a word, for example "サイト利用" split as "サ" and "イト利用" in the Time spent box. The boxes now use `word-break: auto-phrase`, which breaks between phrases in browsers that support it (Chrome and Edge); other browsers keep their normal Japanese line breaking. Long words in other languages still wrap only when they do not fit (`overflow-wrap: break-word` instead of `anywhere`).
- Stylesheet only: no code or database changes, so there is no upgrade step. Purge caches after updating so the new stylesheet is used.
