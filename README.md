# UC3M report template

A ready-to-use LaTeX report template for university assignments, with shared styles, a rendered package reference, and MATLAB helpers for exporting results.

## Start a report

1. Copy the entire `template/` folder into your coursework project, or upload its contents to Overleaf.
2. Edit `settings.tex` with your subject, title, authors, and date.
3. Replace `sections/introduction.tex` with your content and compile `main.tex` from the template folder.

The folder is self-contained: its images and styles travel with the report. See the [quick start](docs/quickstart.md) for local compilation, Overleaf, and adding sections.

## Package reference

Open [Package Reference.pdf](Package%20Reference.pdf) for selectable code and rendered examples. Its sources live in `docs/reference/` and load the same `uc3m-report.sty` as the template. The guide includes block diagrams, tables, row-height presets, phase and gain margins, units, and code listings.

## MATLAB helpers

Export calculated values with `export2latex`, export tables with `table2latex`, and standardize plot appearance with `initialize_plot_configuration`. See the [MATLAB guide](docs/matlab.md) for options and the [runnable examples](matlab/examples/README.md) for complete workflows.

## Repository layout

| Path | Purpose |
| --- | --- |
| `template/` | Copyable report, metadata, sections, images, and shared styles. |
| `docs/` | Quick start, MATLAB guide, and package-reference sources. |
| `matlab/` | Reusable MATLAB functions and runnable examples. |

## Compile directly

Open `template/main.tex` in your LaTeX editor to compile the report, or `docs/reference/main.tex` to compile the reference. Use pdfLaTeX and compile from the folder containing the chosen file. Compile twice to update the contents and references; each PDF is saved beside its source as `main.pdf`. Only a TeX distribution such as MiKTeX or TeX Live is required; there are no build scripts, Python requirements, or automatic GitHub builds.

After checking an updated reference, copy `docs/reference/main.pdf` to the root as `Package Reference.pdf`. See the [quick start](docs/quickstart.md) for commands and Overleaf. Maintenance conventions are in [AGENTS.md](AGENTS.md).

## License

The original code and documentation in this repository are distributed under the [MIT License](LICENSE), except for third-party materials identified below.

UC3M logos and other third-party names, trademarks, and assets are not covered by this repository's MIT License. They remain the property of their respective rights holders. Their inclusion does not grant permission to reuse them or imply endorsement by UC3M; any use must comply with the rights holder's applicable terms.

Using this template does not place the original content of your reports under the MIT License. You retain the rights to the content you create and may choose its license or keep it private. Any template source code you redistribute remains subject to the MIT License, including its copyright and license notice requirements; third-party materials retain their own terms.
