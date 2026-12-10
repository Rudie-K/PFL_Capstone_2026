# Does RPS27L respond to p53 loss in stomach cancer?

Capstone project for Programming for Life Sciences (C7147), University of
Sussex, 2026. It asks one question of real cancer patient data: **does the
expression of my assigned gene change when tumours lose p53 function, and
if so, in which direction?**

| | |
|---|---|
| Gene | **RPS27L** |
| Cancer type | **STAD**, stomach adenocarcinoma (The Cancer Genome Atlas) |
| How it was assigned | Looked up from my Sussex username by the course setup cell |

> [!NOTE]
> This look-up is repeatable as of **06/12/2026**; may be defunct from **01/08/2027**, all other cells should remain functional.

## Answer

RPS27L is about 30% lower in TP53-mutant than in TP53 wild-type stomach adenocarcinomas\
(median difference -0.52 log2 TPM, 95% interval -0.73 to -0.39;\
Mann-Whitney p = 6.6e-16; 200 vs 210 tumours),\
so it behaves like a p53 target that falls when p53 is lost,\
even though tumours as a whole do not differ from normal stomach.

![RPS27L in STAD: normal tissue and tumours by TP53 status](results/RPS27L_STAD_comparison.png)

| Comparison | Samples | Median difference (log2 TPM) | 95% interval | p |
|---|---|---|---|---|
| Tumour vs normal | 414 vs 174 | +0.03 | -0.06 to 0.14 | 0.26 |
| TP53 mutant vs wild-type | 200 vs 210 | -0.52 | -0.73 to -0.39 | 6.6e-16 |

Differences are between group medians; p-values are from two-sided
Mann-Whitney U tests; intervals are 95% bootstrap intervals (Lab 8, notebook 3).
RPS27L is a known direct p53 target (He and Sun, *Oncogene* 2007).

## Extension: is it really p53, or just gene dosage?

TP53-mutant tumours lose a copy of RPS27L twice as often as wild-type ones, and
copy number does track expression, so dosage could in principle explain the
answer above.

It explains about 6% of it: with copy number taken out, the TP53
difference is still -0.52 log2 TPM (95% interval -0.67 to -0.37), and among
tumours with two copies of RPS27L it is -0.49. The full analysis is in
`03_extension.ipynb`.

![RPS27L expression against copy number, and by TP53 status within copy-number classes](results/RPS27L_STAD_dosage.png)

## How to run the notebooks

You need Python 3.12 and [uv](https://docs.astral.sh/uv/). The exact
package versions are pinned in `uv.lock`.

```bash
git clone https://github.com/Rudie-K/PFL_Capstone_2026.git
cd PFL_Capstone_2026
uv sync
code .
```

In VS Code, open a notebook, choose **Select Kernel → Python Environments →
`.venv`**, then **Run All**. Run each notebook from the top. Each one
stands alone, so they can be run in any order.

**Or in Google Colab**, with nothing to install: open a notebook below, then
choose **Runtime → Run all**. The setup cell downloads the data it needs. I ran
all three notebooks in both VS Code and Colab and got the same results.

- [01_cohort_table.ipynb](https://colab.research.google.com/github/Rudie-K/PFL_Capstone_2026/blob/main/01_cohort_table.ipynb): the cohort and Table 1
- [02_p53_analysis.ipynb](https://colab.research.google.com/github/Rudie-K/PFL_Capstone_2026/blob/main/02_p53_analysis.ipynb): the analysis and the answer
- [03_extension.ipynb](https://colab.research.google.com/github/Rudie-K/PFL_Capstone_2026/blob/main/03_extension.ipynb): the gene dosage extension

**The data is not in this repository.** It is de-identified patient data
supplied by the course, and is not ours to redistribute. On first run the
setup cell downloads the files it needs from the course repository,
[HocheggerLab/tcga-capstone-2026](https://github.com/HocheggerLab/tcga-capstone-2026),
so an internet connection is needed. If you have the course download, copy
its `data/` folder into this one and the notebooks run offline.

## What is in here

```
01_cohort_table.ipynb    cleans the raw patient export and builds Table 1
02_p53_analysis.ipynb    the analysis, the figure and the one-sentence answer
03_extension.ipynb       the extension: is it p53, or gene dosage? (Option B)
results/                 the saved figures, shown above
pyproject.toml, uv.lock  the Python environment, so it can be rebuilt exactly
.vscode/                 editor settings (format-on-save off, to protect the check cells)
```

## Code design

- **Missing values first:** `load_and_clean` reads the sample code as text, so
  "01" keeps its leading zero, and turns every spelling of "missing" into NaN
  before anything becomes a number.
- **Unknown is not wild-type:** `compare_groups` drops tumours with no TP53
  status before splitting the groups, so they cannot be counted as wild-type.
- **Medians, not means:** samples with zero expression sit at a floor (log2 of
  0.001), which would drag a mean. I compare medians with a Mann-Whitney test,
  which does not assume normal data.
- **Same interval every run:** the bootstrap is seeded, so the 95% interval does
  not shift between runs.
- **Two ways to remove dosage:** the extension subtracts a fitted copy-number
  line, then separately compares groups within copy-number classes, which needs
  no straight-line assumption. Both give about -0.5.

## Testing

- **Unknown status:** my check confirms the 4 STAD tumours with unknown TP53
  status are left out of the comparison.
- **Symmetry:** swapping the two groups must flip the sign of the difference and
  leave p unchanged.
- **Class edges:** copy numbers of exactly -0.1 and 0.1 must count as two copies,
  and -0.11 and 0.11 must not. An off-by-one mistake would hide there.
- **A known answer:** on a table where expression is exactly 1 + 2 x copy number,
  `remove_dosage` must find that line, leave every residual at 0, and not change
  the original table.

## Data and credits

The data is real and de-identified. The barcodes are public pseudonyms, not
names. It comes from the open-access tier of two public projects, prepared
for this module by the course team:

- **The Cancer Genome Atlas (TCGA).** The results shown here are in whole or
  part based upon data generated by the TCGA Research Network:
  https://www.cancer.gov/tcga.
- **The Genotype-Tissue Expression (GTEx) Project**, which supplies the
  normal tissue. GTEx was supported by the Common Fund of the Office of the
  Director of the National Institutes of Health, and by NCI, NHGRI, NHLBI,
  NIDA, NIMH and NINDS.

Processing and access, as cited by the course:

- Expression: Vivian J *et al.* Toil enables reproducible, open source, big
  biomedical data analyses. *Nat Biotechnol* **35**, 314-316 (2017).
- Access: Goldman MJ *et al.* Visualizing and interpreting cancer genomics
  data via the Xena platform. *Nat Biotechnol* **38**, 675-678 (2020).
- TP53 mutation calls: Ellrott K *et al.* Scalable open science approach for
  mutation calling of tumor exomes using multiple genomic pipelines.
  *Cell Syst* **6**, 271-281 (2018).
- Copy number: Hoadley KA *et al.* Cell-of-origin patterns dominate the
  molecular classification of 10,000 tumors from 33 types of cancer.
  *Cell* **173**, 291-304 (2018).
- Clinical follow-up: Liu J *et al.* An integrated TCGA pan-cancer clinical
  data resource to drive high-quality survival outcome analytics. *Cell*
  **173**, 400-416 (2018).

The notebook templates, check cells and data preparation are by the course
team ([HocheggerLab/tcga-capstone-2026](https://github.com/HocheggerLab/tcga-capstone-2026)).
