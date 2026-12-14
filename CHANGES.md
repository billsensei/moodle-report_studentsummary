# Changes since 0.6.1

The full history is in `changelog.md`.

## 0.6.2 (2026-12-14) - beta

- The time shown beside "In activities and resources" no longer breaks across lines (for example "6h / 45 / m") in the Time spent box; where the box is narrow it now sits on its own line under the label.
- The `LICENSE` file now holds the GNU General Public License v3, matching the file headers, README and `composer.json`. Earlier releases shipped the GNU Affero General Public License text there by mistake.
- Added the licence header to `styles.css` and a comment explaining the one `PARAM_RAW` value.
- No database changes, so there is no upgrade step. Purge caches after updating so the new stylesheet is used.
