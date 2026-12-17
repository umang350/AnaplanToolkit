# Changelog

Per-release notes for 2.9.0 onward live in `.github/release-notes/`; earlier entries below are
summarised from the commit history.

## 2.13.0

See [.github/release-notes/2.13.0.md](.github/release-notes/2.13.0.md).

- Actions › Run: import files chosen on the start screen (or named in a File column) are uploaded to their imports
  just before each import runs, on every model; Check plans which file goes to which import and skips a row it can't
  place. Without a file an import runs from the one stored in the model, as before.
- Actions › Run: Anaplan's per-action refusal ("You are not authorized to run …") is read at Check and points to
  Roles › Actions; "A non-Anaplan error occurred" is explained as a likely missing action ID; the tab's model gets a
  session of the extension's own too (the page's only as fallback).
- Actions › Run: faster Check over many models (one handshake per model, sessions kept across runs, four models at a
  time); the model list's workspace wins over the CSV's, swapped Model ID / Workspace ID columns are swapped back,
  and downloads are named after the model whenever its name can be found.
- Actions › Run progress: one line per phase, and the step list scrolls; upload start screens grow with their content.
- Search: when any row contains the query as typed, only those rows are shown.

## 2.12.1

See [.github/release-notes/2.12.1.md](.github/release-notes/2.12.1.md).

- New logo (toolbar icon, panel footer, report headers) and a refreshed side panel: filled selected tab, lighter
  sub-tabs, pill *Get data* button, clearer focus, shadowed cards on Summary.
- Summary: the repeated header is removed; the other views' header reads "Anaplan Toolkit".
- Footer: the logo and name link to umang.dev/anaplan, the author to umang.dev; `homepage_url` is umang.dev.
- Actions › Run: downloaded export files always start with the model's name.

## 2.12.0

See [.github/release-notes/2.12.0.md](.github/release-notes/2.12.0.md).

- **Actions › Run** (new): runs processes, imports, exports and other actions one after another from a CSV of type, name
  and ID, on the model in the tab or - with a Model ID (and Workspace ID) column - on other models, **without opening
  them** (the extension makes its own session with each model's server, the way Anaplan's page does on opening one).
  Each row is validated first (nothing starts) and the run asks for the count to be typed. Anaplan's own result is shown
  per action, a failed action does not stop the run unless asked (Stop always does), exports can be downloaded as each
  finishes (the model's name goes in front of the file's when several models run), and the run can be paused and saved
  as a report and a log. An import runs from the file stored in the model.
- **Structure › Create Modules** and **Create Items** (new): create modules - with the lists and subsets they apply to -
  and line items (with a formula and a Number or Boolean format) from a CSV, or add line items to modules that exist.
- **Analysis** (new group): **Impact** (which formulas use each line item and which it uses, directly and
  downstream, with modules and App pages reached), **Lint** (checks against Anaplan's Planual, each finding showing the rule's own number, plus a Housekeeping tab) and
  **Formulas** (word, phrase and regular-expression search over every formula).
- Summary: **Documentation (.md)** and **Copy context for AI** build the model's structure and formulas
  from the cached reports; nothing is sent anywhere by the extension.
- Summary > Settings: switch the Planual badges (Blueprint view) and the Planual editor markers off, independently.
- Planual findings in the formula editor (markers with the rule number, linked) and as badges on line items in the Blueprint grid.
- Formula editor: hovering a line item shows *Used by* / *Depends on*, and a module shows the modules it
  feeds and is fed by.

## 2.11.1

See [.github/release-notes/2.11.1.md](.github/release-notes/2.11.1.md). Formula editor: Cmd/Ctrl+click to open
references, hover details for references and functions, markers; the same click and a hover card in the
Blueprint grid's Applies To column.

## 2.10.0

See [.github/release-notes/2.10.0.md](.github/release-notes/2.10.0.md). Module deletes batched, modules a
process uses no longer attempted, run log export, Lock Monitor and accessibility fixes, CI check.

Changes that went in under *Unreleased* before this release:

- Lock Monitor: a crash in its loop is now shown in the panel instead of leaving it silently dead.
- Delete reports: the panel refuses a delete request whose rows are not a list of objects.
- The panel and Summary no longer re-render every 30s while hidden; they catch up when shown again.
- Accessibility: visible keyboard focus, slower (not stopped) spinners under reduced-motion, arrow/Home/End
  keys and roving tabindex on the tab bars, and a live-region progress list.
- New CI check: manifest JSON, a syntax check of every script, and a package build.
- Housekeeping: removed the dead popup (`popup.html`, `chunks/popup-*.js`) and the two `.retired`
  view snapshots; `package.sh` now fails on a top-level HTML/JS/CSS file missing from its list and
  no longer ships `README.md`; CLAUDE.md and README corrected to match.

## 2.9.0

See [.github/release-notes/2.9.0.md](.github/release-notes/2.9.0.md). Delete Modules, whole-module
deletes in Delete Line Items, faster and more stable large deletes.

## 2.8.0

- Delete Line Items plans its order from the formulas; added Pause / Resume and auto-save of the report.
- Store listing gets a searchable title and summary; builds refuse a `version_name` that differs from `version`.

## 2.7.0

- Pages › Line Items: every line item shown on chosen App pages.
- Actions rewritten as a hand-written view so large models no longer hang; large tables no longer hang on search and sort.
- Formatting rules on hidden or filtered line items are tagged.
- Firefox-only manifest keys stripped from the Chrome build; Svelte templates built with `DOMParser` instead of `innerHTML`.
- Lock Monitor: API token and password login removed.

## 2.6.0

- Added the Lock Monitor: live model status every second, saved runs, selectable interval and length,
  opt-in notifications, continue/clear a report.
