# Changelog

## 0.6.3 (2026-12-28) - beta

- Japanese text in a narrow box no longer breaks in the middle of a word, for example "サイト利用" split as "サ" and "イト利用" in the Time spent box. The boxes now use `word-break: auto-phrase`, which breaks between phrases in browsers that support it (Chrome and Edge); other browsers keep their normal Japanese line breaking. Long words in other languages still wrap only when they do not fit (`overflow-wrap: break-word` instead of `anywhere`).
- Stylesheet only: no code or database changes, so there is no upgrade step. Purge caches after updating so the new stylesheet is used.

## 0.6.2 (2026-12-14) - beta

- The time shown beside "In activities and resources" no longer breaks across lines (for example "6h / 45 / m") in the Time spent box; where the box is narrow it now sits on its own line under the label.
- The `LICENSE` file now holds the GNU General Public License v3, matching the file headers, README and `composer.json`. Earlier releases shipped the GNU Affero General Public License text there by mistake.
- Added the licence header to `styles.css` and a comment explaining the one `PARAM_RAW` value.
- No database changes, so there is no upgrade step. Purge caches after updating so the new stylesheet is used.

## 0.6.1 (2026-12-06) - beta

- The summary boxes now change their column count with the width of the report measured in `rem` (container queries: one column, two from 30rem, four from 48rem), not with fixed screen widths. With a larger text size, such as the Accessibility plugin's 200% or 300%, or the browser's, the boxes now stack and the labels stay whole. Before, labels like "Activities completed" were cut off by the next box. Long words in a box now wrap (`overflow-wrap: anywhere`). Print layout is unchanged (four columns).
- Checked with `local_accessibility` 3.0.9 on Moodle 5.3 (PHPUnit 73 tests / 434 assertions and Behat 23 scenarios / 184 steps pass; phpcs and stylelint are clean; stylelint's validator does not know container queries, so three lines carry a `stylelint-disable-next-line csstree/validator` comment): its fonts (OpenDyslexic, Lexend, Atkinson Hyperlegible) apply to the whole report, and there is no horizontal scrolling at 200% or 300%.
- Stylesheet only: no code or database changes, so there is no upgrade step. Purge caches after updating so the new stylesheet is used.

## 0.6.0 (2026-11-12) - beta

- Each box can now have its own **text colour**, next to its background colour, under Site administration > Plugins > Reports > Student summary. Empty uses the palette's text colours. The text colour applies to everything in the box, including the labels, notes and progress bars.
- A box's background and text colour are checked together for contrast (at least 4.5:1, WCAG AA). A dark background is now accepted when a light text colour is chosen for the box, and a text colour that is too close to its background is refused. If a saved pair does not meet the minimum when the report is shown, the report uses the background alone, then the text colour alone, then the palette.
- New lang strings: `textcolour_*` (one per box), `textcolour_desc`, `textcolourlowcontrast`. New PHPUnit tests for the text colours and the settings check.
- No database changes, so there is no upgrade step. Purge caches after updating: Moodle keeps the plugin's stylesheet in the theme cache, and without a purge the new text colours are not applied.

## 0.5.5 (2026-11-12) - beta

- Fixes the Behat scenario for the Settings link on the Plugins overview page (`tests/behat/settings.feature`): it used a step Moodle does not define. Moodle Plugin CI now passes on Moodle 4.5 to 5.3. Also, the CI workflow can be started by hand.
- No code or database changes, so there is no upgrade step.

## 0.5.4 (2026-11-12) - beta

- The built React files in `js/esm/build` (`Toolbar.js`, `Toolbar.dev.js`) now start with the standard Moodle license header, which core's build step drops. New `tools/esm-banner.py` puts it back; run it after `grunt esm`. The component's behaviour is unchanged.
- New GitHub Actions workflow (`.github/workflows/ci.yml`) running Moodle Plugin CI on Moodle 4.5 to 5.3.
- No code or database changes, so there is no upgrade step.

## 0.5.3 (2026-10-31) - beta

- The Plugins overview page (Site administration > Plugins > Plugins overview) now shows a **Settings** link in this plugin's row. Core leaves that cell empty for every report plugin, so a Hooks API callback (`before_footer_html_generation`, only on `/admin/plugins.php`, only for users with `moodle/site:config`) loads a small AMD module, `report_studentsummary/plugins_overview`, which adds the link. If core ever shows a link there itself, the module does nothing.
- The "Plugin settings" link on the report pages stays.
- New file `db/hooks.php` and class `report_studentsummary\local\hook_callbacks`. New Behat scenario for the link.
- No database changes, so there is no upgrade step. Purge caches after updating so Moodle reads the new hook.

## 0.5.2 (2026-10-31) - beta

Accessibility fixes found in a code review against WCAG 2.1 AA.

- Heading order. A single report is now h2 (student) then h3 (boxes) under the page's h1. On the course page the title is an h2, each student's name an h3 and the boxes h4. Before, the course page went h3, h2, h2.
- Each **Print this one** button on the course page now names its student for screen readers ("Print this one Alice Anderson"). The visible text is unchanged.
- The course and grade tables are named by their box heading (`aria-labelledby`).
- No new lang strings and no database changes, so there is no upgrade step.

## 0.5.1 (2026-10-28) - beta

- The tick boxes of **Courses to include** on the course page (Student summaries, all students) are now evenly spaced, one course per line. In 0.5.0 the gaps between them varied.
- No database changes, so there is no upgrade step.

## 0.5.0 (2026-10-27) - beta

- Choose which courses go into a summary. On a single student's report, **Courses to include** limits every box (activities, resources, average grade, time, courses, current grades) to the chosen courses; empty means all. On the course page (all students), **Courses to include** is a list of courses with a tick box each, and limits every summary to the ticked courses.
- The choice is kept in the address (`courseids[]`), so it carries over to paging and printing.
- It can only narrow a report: courses the viewer may not see stay out. Time outside any course is left out when courses are chosen.
- New lang strings: `allcourses`, `coursestoinclude`, `coursestoinclude_note`.
- No database changes, so there is no upgrade step.

## 0.4.6 (2026-10-27) - beta

- Administrators (`moodle/site:config`) see a "Plugin settings" link at the top of the single-student and course pages. Core shows no Settings link for report plugins on the Plugins overview page. The link is hidden when printing.
- README gives the direct address of the settings page.
- No database changes, so there is no upgrade step.

## 0.4.5 (2026-10-26) - beta

- On Moodle 5.3 and later, the toolbar on the course page (Student summaries, all students) is drawn with the Moodle Design System: the Select all checkbox and the Print selected button are design system components, mounted by core's React support. The plugin ships its own build in `js/esm/build`, and uses core's copy of React and the design system.
- On Moodle 4.5 to 5.2, or if the build is missing, the page shows the previous Bootstrap toolbar. Nothing changes in how selecting and printing work.
- New Behat scenario for Select all.
- `tools/deploy.sh` also copies the plugin into the 5.3 tree and skips `node_modules`.
- No database changes, so there is no upgrade step.

## 0.4.4 (2026-10-25) - beta

- The course page (Student summaries, all students) now logs a `report_viewed` event for each student shown, so a search of the log for who viewed a student's report also finds views from the course page.
- Fewer database queries per report: the user is loaded once per report instead of once per course, and only the id is read (no password hash).
- `course.php` requires login before it looks up the course, so a visitor who is not logged in learns nothing about course ids.
- A failure while updating the "n selected" text on the course page is now reported instead of being an unhandled error.
- Declares the supported Moodle range (4.5 to 5.3).
- README: explains who counts as a "student" on the course page.

## 0.4.3 (2026-10-25) - beta

- **Security fix:** 0.4.2 still showed the real course total when every graded item behind it was hidden from the student. The total is now withheld (or shown as empty) in that case too, matching the core grade reports. Upgrading from 0.4.2 or earlier is recommended.
- The date filter no longer puts the session key in the address. The form is posted and then redirected to a clean address carrying only the dates (and the group and page size on the course page), so the key no longer appears in the address bar, browser history or the footer of a printed page.

## 0.4.2 (2026-10-25) - beta

- **Security fix:** the Current grades box showed a student the real course total even when it included grade items hidden from them, so a student could work out a hidden grade by subtraction. The total now follows the same rules as the core grade reports for viewers who may not see hidden grades:
  - "Hide totals if they contain hidden items" (the Moodle default): the total shows as Hidden.
  - "Show totals excluding hidden items": the total is recalculated without the hidden items.
  - "Show real totals": unchanged.
  - If the user report and overview report settings differ, the stricter one applies. Teachers and others who hold `moodle/grade:viewhidden` still see the real total.
  - Affects every earlier release (0.1.0 to 0.4.1); upgrading is recommended.
- The privacy reason string now mentions that report views are recorded in the standard log.

## 0.4.1 (2026-10-25) - beta

- Security hardening: the course page (Student summaries, all students) now loads only the user columns it needs (name, picture, status) instead of the whole user row, so password hashes and other unused fields are never read into memory.
- The select-student label is built in PHP and escaped by the template, so a name containing braces or commas cannot break the label.

## 0.4.0 (2026-10-24) - beta

- New: **Student summaries (all students)** for teachers. Open it from the course **Reports** page (or `report/studentsummary/course.php?id=<course id>`).
  - One summary per active student of the course, each on its own A4 page when printed.
  - Tick boxes choose who prints; **Print selected** prints the ticked students, **Print this one** prints a single student.
  - Group menu (respects separate groups), one date range for the whole class, and 10/25/50/100 students per page (default 25).
  - Needs `report/studentsummary:viewall` in the course. Each student is subject to the same rules as a single report (hidden grades, separate groups, suspended users).
  - New event: `\report_studentsummary\event\course_report_viewed`.
- Fixed: README had leftover merge-conflict markers.

## 0.3.0 (2026-10-24) - beta

- New: choose the report colours (Site administration > Plugins > Reports > Student summary > Report colours).
  - A ready-made palette: Default (soft pastels), High contrast, Greyscale (for black-and-white printing) or Earth tones.
  - Optional per-box background colours, as #rrggbb. The border is derived automatically.
  - Colours that would make the text hard to read (contrast below 4.5:1, WCAG AA) are refused on the settings page and ignored by the report. Non-hex values are refused.
  - The colours apply on screen and on the printed A4 page. With nothing configured the report looks exactly as before.

## 0.2.1 (2026-10-24) - beta

- Estimated time spent is now cached for 10 minutes in the viewer's session cache (new `db/caches.php`), so repeated views no longer rescan the log. The cache ends with the session; nothing is stored persistently.
- "Maximum courses listed" now accepts only whole numbers from 1 to 50 (checked on the settings page and again when the report is built).

## 0.2.0 (2026-10-24) - beta

- Security review (Phase 7):
  - Teachers whose enrolment is suspended or expired can no longer view reports.
  - Grades follow gradebook permissions (`moodle/grade:viewall`, and for students "Show gradebook to students").
  - Time spent is limited to courses the viewer may see.
  - A missing, deleted, suspended or unauthorised user now gives the same permission error.
- Added privacy provider test.

## 0.1.0 (2026-10-23) - alpha

- Initial development version: report page, A4 print styles, capabilities, settings, events, PHPUnit and Behat tests.
