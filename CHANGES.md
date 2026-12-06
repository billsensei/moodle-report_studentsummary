# Changes since 0.6.0

The full history is in `changelog.md`.

## 0.6.1 (2026-12-06) - beta

- The summary boxes now change their column count with the width of the report measured in `rem` (container queries: one column, two from 30rem, four from 48rem), not with fixed screen widths. With a larger text size, such as the Accessibility plugin's 200% or 300%, or the browser's, the boxes now stack and the labels stay whole. Before, labels like "Activities completed" were cut off by the next box. Long words in a box now wrap (`overflow-wrap: anywhere`). Print layout is unchanged (four columns).
- Checked with `local_accessibility` 3.0.9 on Moodle 5.3 (PHPUnit 73 tests / 434 assertions and Behat 23 scenarios / 184 steps pass; phpcs and stylelint are clean; stylelint's validator does not know container queries, so three lines carry a `stylelint-disable-next-line csstree/validator` comment): its fonts (OpenDyslexic, Lexend, Atkinson Hyperlegible) apply to the whole report, and there is no horizontal scrolling at 200% or 300%.
- Stylesheet only: no code or database changes, so there is no upgrade step. Purge caches after updating so the new stylesheet is used.
