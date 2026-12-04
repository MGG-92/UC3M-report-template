# Changelog

## Unreleased

### Changed

- Compile LaTeX directly beside its sources; remove build scripts, automatic ZIP packaging, and the GitHub compilation workflow.
- Keep generated MATLAB examples beside their scripts and fix the shared package name when loaded through a relative path.

- Separate the copyable report (`template/`), documentation (`docs/`), and MATLAB utilities (`matlab/`).
- Introduce `uc3m-report.sty` as the shared style entry point and `settings.tex` for report metadata.
- Rename the reference entry point from `LaTeX/dev.tex` to `docs/reference/main.tex` and update internal paths.
- Move the detailed MATLAB documentation out of the README.

### Added

- Homework-5 reference examples for measured paragraph indents (`changepage`), multiline table headers, grouped rows, and named mathematical operators.

- A minimal report body and quick-start documentation.
- Runnable MATLAB value and table export examples with accompanying LaTeX documents.

The root `Package Reference.pdf` remains the published reference. Existing coursework is outside this migration.
