# Predicting Meropenem Resistance in *Klebsiella pneumoniae*: DNA Language Models vs. XGBoost

*Genome-to-phenotype AMR prediction comparing fine-tuned DNA language models (`DNABERT`, `DNABERT-2`, `Nucleotide Transformer`) against gene-feature gradient boosting (`AMRFinderPlus` + `XGBoost`), with lineage-aware splits, a rule-based baseline and clinical error rates (VME / ME).*

---

## Overview

Carbapenem-resistant *K. pneumoniae* is a WHO critical-priority pathogen. Meropenem resistance is mostly explained by acquired carbapenemases (*bla*KPC, *bla*NDM, *bla*OXA-48-like, *bla*VIM, *bla*IMP), sometimes combined with ESBL/AmpC genes and loss of the outer-membrane porins OmpK35/OmpK36. The question this project asks is whether DNA language models add anything beyond curated AMR-gene detection, and whether results hold up once population structure is controlled. *K. pneumoniae* is highly clonal (e.g. ST258/ST11 dominate KPC carriage), so a random train/test split mostly measures how well a model memorises lineages.

1. **Dataset (the baseline everything is measured on):** a manually curated, assembled export from the EMBL-EBI AMR data portal in `data/amr_records.csv` — ~4.9k *K. pneumoniae* meropenem AST records with CLSI- and EUCAST-reinterpreted phenotypes, assembly/BioSample accessions, AST method, year, country and isolation source. The portal aggregates PATRIC/BV-BRC and CABBAGE literature-curated records, so provenance is tracked per row. Assemblies are downloaded by accession with `ncbi-datasets`.
2. **Typing & Population Structure:** `mlst` / `Kleborate` STs and `Mash` distance clusters to define lineage-aware splits.
3. **Annotation:** `AMRFinderPlus --organism Klebsiella_pneumoniae --plus` on every assembly. It is the single source of both model inputs: the gene/mutation calls become tabular features, and its nucleotide output gives the sequences.
4. **Baselines:**
   * **Rule-based:** AMRFinderPlus carbapenemase present → resistant.
   * **XGBoost on genomic features:** gene/mutation presence–absence matrix (+ optional k-mer counts), with SHAP explanations.
5. **DNA Language Models on sequences:** fine-tune `DNABERT` (k-mer), `DNABERT-2` (BPE) and `Nucleotide Transformer` on the AMRFinderPlus nucleotide hits (carbapenemase, β-lactamase and OmpK35/36 porin loci). Whole genomes are far beyond their context windows, so the input design is part of the experiment.
6. **Evaluation:** balanced accuracy, AUROC, F1, plus **very major error (VME)** and **major error (ME)** rates, reported on random vs. ST-held-out vs. Mash-cluster-held-out splits.

---

## Pipeline Architecture

```text
data/amr_records.csv  —  curated EMBL-EBI AMR portal export (meropenem AST: BioSample, assembly, phenotype)
  │
  ▼
[ncbi-datasets download assemblies] ──► [mlst / Kleborate ST] + [Mash sketch ─► clusters]
  │                                                     │
  ▼                                                     ▼
[AMRFinderPlus --organism Klebsiella_pneumoniae --plus]   lineage-aware splits (random · ST · cluster)
  │
  ├──► [rule: carbapenemase ⇒ R] ─────────────────────────────┐
  ├──► [gene/mutation matrix (genomic features) ─► XGBoost ─► SHAP] ──┤
  └──► [AMRFinderPlus nucleotide hits ─► DNABERT · DNABERT-2 · NT] ───┤
                                                              ▼
                     [metrics per split: bal. acc · AUROC · VME · ME]
                                                              ▼
                                         [comparison report / figures]
```

---

## Results

*Will be populated as each phase is completed.*

| Model | Split | Balanced Acc. | AUROC | VME % | ME % |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Rule-based (carbapenemase)** | random / ST-held-out | *TBD* | — | *TBD* | *TBD* |
| **XGBoost (AMRFinderPlus features)** | random / ST-held-out | *TBD* | *TBD* | *TBD* | *TBD* |
| **DNABERT (6-mer)** | random / ST-held-out | *TBD* | *TBD* | *TBD* | *TBD* |
| **DNABERT-2** | random / ST-held-out | *TBD* | *TBD* | *TBD* | *TBD* |
| **Nucleotide Transformer** | random / ST-held-out | *TBD* | *TBD* | *TBD* | *TBD* |

> Reference points: FDA/CLSI acceptance criteria for AST devices are roughly VME < 1.5% and ME < 3%.

---

## Project Roadmap & TODOs

### Phase 0: Environment & Fine-tuning Smoke Test
- [x] Pixi environments: `default` (ncbi-datasets, Mash, mlst, pandas, scikit-learn, XGBoost, SHAP), `amrfinder`, `kleborate`, `dnalm` (PyTorch 1.13.1 + Transformers 4.29.2, pinned to the DNABERT-2 reference setup). Committed `pixi.lock`.
- [x] Reproduce DNABERT-2 fine-tuning on the GUE benchmark (`GUE/EMP/H3`) with `train.py` (`pixi run -e dnalm smoke`).
- [ ] Record smoke and full GUE results to confirm the training setup works before moving to AMR data.

### Phase 1: Data
- [ ] Finish curating `data/amr_records.csv` (EMBL-EBI AMR portal export): keep *K. pneumoniae* and meropenem, prefer the `Updated_phenotype_CLSI` / `Updated_phenotype_EUCAST` columns, resolve standard conflicts and drop "intermediate" (or analyse it separately); dedupe by BioSample and record which rows came from PATRIC vs. CABBAGE.
- [ ] Download assemblies (`datasets download genome accession --inputfile`); QC assembly size and contigs; store under `data/genomes/` (gitignored).
- [ ] Record class balance, country/year and ST distribution.

### Phase 2: Features & Splits
- [ ] `amrfinder -n --organism Klebsiella_pneumoniae --plus` per genome → binary gene/mutation matrix.
- [ ] `Kleborate` STs and resistance scores; `mlst` as a cross-check.
- [ ] `mash sketch` / `mash dist` → hierarchical clusters at several distance thresholds.
- [ ] Build split definitions: random stratified, ST-held-out (GroupKFold by ST), cluster-held-out.

### Phase 3: Models
- [ ] Rule-based baseline from AMRFinderPlus carbapenemase calls.
- [ ] XGBoost with nested CV; SHAP to confirm the model relies on known mechanisms.
- [ ] Sequence datasets for the language models: take the AMRFinderPlus nucleotide output (AMR genes + OmpK35/36 regions) into `train/dev/test.csv` in the GUE format (`sequence,label`).
- [ ] Fine-tune DNABERT (`src/run_dnabert1.sh`), DNABERT-2 (`src/run_dnabert2.sh`) and Nucleotide Transformer (`src/run_nt.sh`); optionally LoRA (`--use_lora`).

### Phase 4: Evaluation & Write-up
- [ ] Metrics per model × split: balanced accuracy, AUROC, F1, VME, ME, with bootstrap CIs.
- [ ] Error analysis: misclassified isolates by ST, mechanism and phenotype measurement.
- [ ] Figures and short write-up: does any language model beat the rule-based baseline under lineage-aware splits?

---

## Repository Structure

```text
kleb-amr-ml/
├── pixi.toml / pixi.lock   # environments & task shortcuts (committed)
├── README.md
├── data/amr_records.csv    # curated EMBL-EBI AMR portal export (committed)
├── data/genomes/           # downloaded assemblies (not committed)
├── train.py · test.py · src/ · Makefile
│                           # fine-tuning scripts adapted from DNABERT-2; kept
│                           # locally, not committed — see Acknowledgements
├── sample_data/ · GUE/     # GUE benchmark / sample splits (not committed)
└── output/                 # checkpoints & metrics (not committed)
```

---

## Quick Start

```bash
git clone https://github.com/nesirli/kleb-amr-ml.git
cd kleb-amr-ml
pixi install --all
pixi run -e dnalm test     # DNABERT-2 embedding check
pixi run -e dnalm smoke    # 100-step fine-tuning on GUE/EMP/H3 (needs GUE/ downloaded)
```

---

## Acknowledgements
`train.py`, `test.py` and the `src/run_*.sh` scripts are adapted from the [DNABERT-2](https://github.com/MAGICS-LAB/DNABERT_2) repository (Zhou et al., 2023) and are not redistributed here — clone them from upstream. The GUE benchmark is from the same work.

## Disclaimer
Built for bioinformatics learning, portfolio demonstration and research benchmarking with public data. Predictions are not a substitute for laboratory AST.
