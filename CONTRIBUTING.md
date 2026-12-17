# Contributing

Thank you for helping. Corrections, new chapters and translations are all welcome, in English or Bahasa
Indonesia. Bahasa Indonesia: [CONTRIBUTING.id.md](CONTRIBUTING.id.md).

For a small fix (a typo, a broken link), edit the file on GitHub and open a pull request. For anything
larger, open an issue first so the work is not done twice.

## Set up

```bash
git clone https://github.com/osgeoid/health-accessibility.git
cd health-accessibility
conda env create -f environment.yml
conda activate health-accessibility
python tools/site.py preview
```

You also need [Quarto](https://quarto.org/docs/get-started/) 1.11 or later on your PATH. `preview` opens
the site in your browser and reloads it as you save.

## Write or change a chapter

- Start a new chapter with `python tools/new_chapter.py NN name "Title"` (`--lang id` for Indonesian,
  `--qmd` for a page without code). It is added to `tutorial.yml`; edit its `summary` there.
- Follow the shape of the existing chapters (Chapter 10 is a typical one): front matter with `glance`, learning
  objectives, "Before running", numbered sections, a section "Check: ..." against something outside the chapter, a
  checkpoint at the end, troubleshooting, what comes next.
- **Use plain titles.** The titles of the tutorial, chapters, sections, maps and charts name the subject or the
  method: "Travel on roads", not "The long road to care". No poetic titles, metaphors or wordplay. File names
  follow the title.
- **Measure it or cite it.** Every number and fact comes from a row of `ledger.md`, cited in the text as
  "ledger L1". A measured row names its script, usually `qgis/check_chNN.py`. Add the row first, then the sentence.
- The check scripts run with the Python of QGIS, which has PyQGIS and GRASS (on Windows, OSGeo4W's
  `python-qgis.bat qgis/check_chNN.py`); each runs the chapters before it first, so a full run takes hours. The
  models of Chapters 13 and 15 and the layouts of Chapter 16 are built by `qgis/model_ch13.py`, `qgis/model_ch15.py`
  and `qgis/layout_ch16.py`, which the checks and the screenshots both use: change them there.
- Screenshots are taken by script in a clean QGIS profile: `python qgis/shoot.py chNN` runs `qgis/shots_chNN.py`,
  then `python figures/annotate.py chNN` writes `en/images/` and `id/images/`. Give every figure alternative text
  (`fig-alt`).
- Keep data out of the repository, apart from the small files in `sample-data/` and the scripts that made them.

## Correct or extend the translation

The Indonesian chapters in `id/` are built, so do not edit them directly. Their text is in `i18n/id/chNN.yml`, next to
the English in `i18n/en/chNN.yml`; agreed terms and the rules for numbers are in [`i18n/glossary.md`](i18n/glossary.md).

1. Change the Indonesian text in `i18n/id/chNN.yml`.
2. `python tools/i18n.py build NN` writes the chapter `id/NN-name.qmd`.
3. `python tools/translations.py` shows whether each translation is current.

When the English changes, the build stops and names the sections to translate again. Details:
[`i18n/README.md`](i18n/README.md).

A new chapter that has no translation yet can be started with `python tools/translations.py start id/NN-name`, which
copies the English, translated in place, recorded with `python tools/translations.py stamp id/NN-name`, and then moved
into `i18n/` with `python tools/i18n.py export NN`. Add its Indonesian title and summary to `tutorial.yml`.

## Before opening a pull request

```bash
python tools/site.py render
```

This prepares the generated pages, checks notebook sizes, renders the site and checks it. It should end
with `check_site: ok`. The same checks run on GitHub for every pull request.

## Files you should not edit

`tools/prepare.py` writes these before every render, and they are not committed: `_nav.yml`,
`_translation-status.json`, `en/_chapters.md`, `id/_chapters.md`, `en/untranslated/`,
`id/untranslated/`, `en/sources.qmd`, `id/sources.qmd`. Edit `tutorial.yml` and `ledger.md` instead.
