# Safe to Paste? — Using AI Responsibly at Work

Supporting source and reproducibility materials for the opinion article by **Ajay Ghosh**.

## Repository contents

- `safe-to-paste.tex` — article source, including text, tables, chart and references.
- `experiments.py` — synthetic experiments used by the article.
- `results.json` — results snapshot referenced in the article.
- `path.pdf` — Figure 1: prompt journey through a hosted AI service.
- `arch.pdf` — Figure 2: proposed enterprise AI security architecture.
- `sep.pdf` — Figure 3: separation of untrusted reading and trusted writing.
- `requirements.txt` — Python dependencies.

## Reproduce the experiments

Requires Python 3, NumPy and Python-Markdown.

```bash
python -m pip install -r requirements.txt
python experiments.py
```

The script uses fixed seeds. The generated `results.json` should match the reported synthetic results. All test data is synthetic; no customer, employee or production data is used.

## Build the article PDF

The source uses XeLaTeX and the TeX Gyre Termes, TeX Gyre Heros and DejaVu Sans Mono fonts. Install the TeX Gyre fonts in your TeX distribution before compiling.

Keep the three figure PDFs in the repository root, then run:

```bash
xelatex safe-to-paste.tex
xelatex safe-to-paste.tex
```

Alternatively, upload all repository files to Overleaf and select **XeLaTeX** as the compiler. Ensure the required fonts are available in the Overleaf environment.

## Scope and limitations

The experiments are small demonstrations using synthetic inputs. They illustrate selected failure modes and trade-offs; they do not establish that any production AI system is secure. Experiment 2's in-search result is an idealised upper bound based on exact evaluation of all passages, not a realistic vector-search benchmark. Experiment 3 uses a limited synthetic set and does not exercise a real browser.

Interpret the results alongside the methodology and limitations described in the article.

## Disclosure and rights

The article discloses the use of Claude for drafting assistance and test development, with responsibility for the views and work retained by the author.

Copyright © 2026 Ajay Ghosh. All rights reserved for the article text and diagrams. No blanket open-source licence is applied to the article or diagrams by this repository.