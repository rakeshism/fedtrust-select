# FedTrust-Select

Code and results for the paper:

> P. K. Mishra, R. R. Kumar, B. Kumari, *Federated trust learning for privacy-preserving cloud service selection under SLA constraints*, submitted to Information Sciences, 2026.

Clients learn service trust, response time and throughput together with federated matrix factorisation. Raw logs and a private bias per client stay local. Shared updates are protected by secure aggregation with a minimum-count rule. The predictions feed a filter-first CRITIC–BWM–TOPSIS selection pipeline.

## Folder layout

```
notebooks/        Jupyter notebooks, run in the order below
data/processed/   small files made by 00_setup_check (profiles, masks, attributes)
results/          CSV result files and figures used in the paper
requirements.txt  Python packages and versions
```

## Data

We use the public WS-DREAM datasets (Zheng et al., IEEE TSC 2014). They are **not** included here. Download them from https://wsdream.github.io/ (or Zenodo record 1133476) and unzip:

- Dataset 2 (time-aware, 142 users x 4,500 services x 64 slots) into `data/raw/dataset2/`
- Dataset 1 (339 users x 5,825 services) into `data/raw/dataset1/`

## Setup

Python 3.13 was used.

```
pip install -r requirements.txt
```

## Run order

| Notebook | What it does | Main outputs |
|---|---|---|
| `00_setup_check.ipynb` | Checks packages; builds SLA profiles, trust labels, masks (seeds 1–10) and synthetic service attributes (seed 42) | `data/processed/*` |
| `02_pilot.ipynb` | Pilot run and hyperparameter tuning on one mask (10%, seed 1) | `results/pilot_*.csv` |
| `03_e1_prediction.ipynb` | Trust, RT and TP prediction; cold start; selection; trade-off; differential privacy; secure aggregation; sensitivity; time-aware test; figures | `results/e1_*`, `e2*_*`, `e3_*`, figures |
| `04_revision.ipynb` | Revision tests R1–R7 (statistics, attribute seeds, gate threshold, blend weight, uncertainty bounds) | `results/revision/*.csv` |

Notebook 03 was run in parts during development. Run its cells in the order of the section headings, not with "Run All". Full runs take several hours on a laptop CPU.

## Main settings

k = 10, mu = 0.001, Adam learning rate 0.02 (federated) / 0.05 (centralised), E = 2 local steps, 30% of clients per round, trust gate tau = 0.5, CRITIC–BWM blend alpha = 0.5, minimum count m = 2, 200 candidates per selection task.

## Licence

Code: MIT licence (see `LICENSE`). The WS-DREAM data keep their own licence.

## Citation

If you use this code, please cite the paper above. A Zenodo DOI will be added here after release.
