# CKD cross-cohort study: UCI (India) ↔ NHANES 2017–2018 (USA)

Does a CKD prediction model that scores ~98% inside one dataset still work on a different population?
Part A also audits UCI 857, which turns out to duplicate UCI 336.

## Folder layout

```
CKD/
├── ckd_cross_cohort_uci_nhanes.ipynb   # the whole experiment, steps 0-15
├── requirements.txt
├── README.md
├── data/raw/
│   ├── uci/chronic_kidney_disease_full.arff   # UCI 336 (400 patients)
│   ├── uci_857/ckd-dataset-v2.csv             # UCI 857 (200 patients, audit only)
│   └── nhanes/                                # 8 NHANES .xpt files (downloaded on first run)
└── results/                                   # created by the notebook
    ├── run_log.txt                            # everything printed, as evidence
    ├── tables/                                # all result tables (.csv)
    └── figures/                               # all figures (.png, 300 dpi)
```

## Run (Windows, VS Code)

```
cd "F:\Aiub - CSAA -Project\CKD"
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Open `ckd_cross_cohort_uci_nhanes.ipynb` in VS Code, choose the `.venv` kernel (top right), then **Run All**.
The first run needs internet: it downloads 8 NHANES files (~10 MB) into `data/raw/nhanes/`.
Expected run time: 20–40 minutes.

## If the NHANES download fails

Download these 8 files in a browser and put them in `data/raw/nhanes/`:
DEMO_J, BPX_J, BIOPRO_J, CBC_J, ALB_CR_J, DIQ_J, BPQ_J, MCQ_J — from
`https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/<NAME>.xpt`
(or the NHANES 2017–2018 data pages on the CDC website).

## Data sources
- UCI CKD: Rubini, Soundarapandian & Eswaran (2015), UCI ML Repository, doi:10.24432/C5G020
- UCI 857: Risk Factor Prediction of Chronic Kidney Disease, UCI ML Repository (id 857)
- NHANES 2017–2018: CDC / National Center for Health Statistics, public-use files
