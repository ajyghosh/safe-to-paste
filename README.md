# Safe to Paste?

Supporting source and reproducibility materials for **“Safe to Paste? Using AI Responsibly at Work”** by Ajay Ghosh.

This repository contains the LaTeX source for the opinion article, the synthetic experiment script, and the result data used by the article.

## Contents

- `safe-to-paste.tex` — article source, including tables, figures references and bibliography.
- `experiments.py` — generates synthetic test data and experiment results.
- `results.json` — results snapshot referenced by the article.
- `requirements.txt` — Python dependencies.
- `figures/README.md` — required figure asset names and descriptions.

## Reproduce the experiments

Requires Python 3:

```bash
python -m pip install -r requirements.txt
python experiments.py
```

The script uses fixed seeds for repeatability. All experiment data is synthetic and contains no customer, employee or production data.

## Build the article

The LaTeX source uses XeLaTeX and expects three figure PDFs in the repository root:

- `path.pdf` — Figure 1
- `arch.pdf` — Figure 2
- `sep.pdf` — Figure 3

Once those assets are added, run XeLaTeX two or three times:

```bash
xelatex safe-to-paste.tex
xelatex safe-to-paste.tex
```

You can also upload the source and figure assets to Overleaf and select **XeLaTeX**.

> Note: the figure PDFs are not included in this initial source upload. The article source will compile only after the three figure assets listed above are added.

## Scope and limitations

The experiments are small demonstrations using synthetic inputs. They illustrate failure modes and trade-offs; they do not establish that any production AI system is secure. Interpret the results alongside the methodology and limitations in the article.

## Rights

Copyright © 2026 Ajay Ghosh. All rights reserved for the article text and diagrams. The publication states that readers may use its code samples, prompts and templates in their own work. No blanket open-source licence is applied to the article or diagrams by this repository.
