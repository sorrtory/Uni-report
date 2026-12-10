# Latex template for papers

Latex bootstrap template for BMSTU lab reports, courseworks, etc.

For help writing a report or presentation, see [AGENTS.md](./AGENTS.md).

## Setup

Install `latex workshop` vs code extension. Configure it to use xelatex and enable hot reload in [settings](./.vscode/settings.json).

~7.4GB

```bash
sudo apt update
# Texlive
sudo apt install -y texlive-full
# if you wish to fuck around with minimal setup
# sudo apt install -y texlive latexmk texlive-xetex texlive-lang-cyrillic

# Fonts
sudo apt install -y ttf-mscorefonts-installer
```

## Report

Import chapters to the [content.tex](./report/content.tex) from the [Content](./report/Content/) folder where you write your text.

Edit [main.tex](./report/main.tex) to configure the rest.

- [report](./report/) - main latex report code
- [presentation](./presentation/) - Beamer presentation template
- [forms](./forms/) - docx blanks that are needed for coursework
- [examples](./examples/) - latex hints
- [titlepages](./report/TitlePages/) - title pages for coursework, lab, etc.

## Presentation

One slide per file in [Content/](./presentation/Content/), ordered in [content.tex](./presentation/content.tex). Edit the title slide in [aa_title.tex](./presentation/Content/aa_title.tex) and the script in [speech.md](./presentation/speech.md). Put slide images in [Images/](./presentation/Images/) and select the theme in [main.tex](./presentation/main.tex).

```bash
latexmk -cd -xelatex presentation/main.tex
```

### Themes

When adding or updating a theme, build its `example.pdf` from the shared slides. List new themes below with links to their PDF and source.

- IU9 Advanced · [PDF example](./presentation/Themes/IU9advanced/example.pdf) · [Source](https://github.com/TonitaN/Blanks-4LaTeX)
- Metropolis · [PDF example](./presentation/Themes/Metropolis/example.pdf) · [Original theme](https://github.com/matze/mtheme) · [Overleaf variant](https://www.overleaf.com/latex/templates/beamer-metropolis-theme-ncstate-version/ghbrstvqbhpg)
- Mubeamer · [PDF example](./presentation/Themes/Mubeamer/example.pdf) · [Original theme](https://gitlab.fi.muni.cz/external_relations/document_templates/mubeamer)

## Hints

Use git clean to remove all gitignored files

```bash
git clean -fX
```

## See also

- [forked origin](https://github.com/mirea-ninja/Latex-Template-for-Report-Diploma-Thesis) - more examples and details
- [VS code setup](https://github.com/mirea-ninja/Latex-Template-for-Report-Diploma-Thesis/issues/16)
- [typst template](https://github.com/pluttan/typst-bmstu)
- [Blanks-4LaTeX](https://github.com/TonitaN/Blanks-4LaTeX) - BMSTU LaTeX templates, including **title pages**.
