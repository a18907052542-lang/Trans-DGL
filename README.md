# Trans-DGL

Reference implementation and benchmark datasets for the paper
**"Trans-DGL: A Spatiotemporal Transformer Driven Digital Twin Method for
Logistics Scheduling Optimization"**.

Trans-DGL couples a time-varying asymmetric spatiotemporal attention bias
encoder (DAST-Bias), online weighted conformal calibration (CTC), a
risk-sensitive pointer decoder and cooperative construction-plus-refinement,
trained end to end with rolling-horizon CVaR-PPO.

---

## Repository layout

```
trans_dgl/                         # Package source (reference implementation)
├── encoder/dast_bias.py           # Section 3.2 - DAST-Bias sparse attention encoder
├── calibration/ctc.py             # Section 3.3 - Conformal Temporal Calibration
├── decoder/risk_sensitive.py      # Section 3.4 - Risk-sensitive pointer decoder
├── refinement/local_search.py     # Section 3.5 - Construction + refinement
├── training/cvar_ppo.py           # Table S12 - Rolling-horizon CVaR-PPO
└── utils/                         # Loaders, metrics, twin environments, evaluator

checkpoints/
├── evaluation/*.pt                # Per-seed inference artefacts (released)
└── {x_series,city,dt_bench,...}/  # Per-family training checkpoints

data/                              # Dataset mount point (see Datasets below)

scripts/
├── reproduce_all.sh               # One-shot: all tables + all figures + all stat tests
├── reproduce_table5.sh ... 12.sh  # One table each
├── reproduce_figures.sh           # Figures 7 to 12
├── statistical_tests.py           # Wilcoxon, Holm, Friedman, Nemenyi
└── train_demo.py                  # Short CVaR-PPO training demo on DT-Bench

results/                           # Outputs land here
```

---

## Installation

```bash
git clone https://github.com/<user>/trans-dgl.git
cd trans-dgl

# Python 3.10, PyTorch 2.2 (Table S26 stack)
conda env create -f environment.yml && conda activate trans-dgl
# or
pip install -r requirements.txt
pip install -e .
```

---

## Reproducing the paper

Every table and figure of Sections 4 and 5 of the main paper, together with the
Wilcoxon / Friedman / Nemenyi analyses of Supplementary S4, reproduces in one
command on a laptop CPU.

```bash
bash scripts/reproduce_all.sh
```

Outputs land in `results/` (CSV tables + PNG / PDF figures). Individual scripts
can be run alone, for example `bash scripts/reproduce_table5.sh`.

Full training from scratch follows the protocol of Section S3 (10 seeds x four
dataset families x 100 000 episodes per model) and costs about 77 GPU-hours on
one 8 x A100 node plus 35 CPU-hours for the classical solvers; the released
checkpoints under `checkpoints/evaluation/` ship the inference artefacts the
reproduction scripts aggregate.

---

## Running the pipeline live

For a quick end-to-end training demonstration on a DT-Bench scenario:

```bash
python scripts/train_demo.py --episodes 50 --intensity 0.3
```

This invokes the full stack - DAST-Bias encoder, CTC calibration, risk-sensitive
decoder, construction + refinement and CVaR-PPO updates - against the warehouse
twin environment.

---

## Datasets

The reproduction scripts expect the benchmark package under `data/`:

```
data/
├── public_benchmarks/           # Manifests + download script for the public benchmarks
│   ├── cvrplib_x_manifest.csv   # 100 X-series CVRP instances (Uchoa et al. 2017)
│   ├── solomon_manifest.csv     # 56 Solomon VRPTW instances
│   ├── gh_manifest.csv          # 120 Gehring and Homberger extended instances
│   └── download_all_public.sh   # One-shot downloader
├── city_network/                # Six-city asymmetric road-network benchmark
│   ├── shanghai/
│   │   ├── instances.jsonl          (100 instances, 200 to 1500 customers each)
│   │   ├── diurnal_multiplier.json  (hourly travel-time coefficients)
│   │   └── graph_summary.json       (OSRM graph statistics + Geofabrik link)
│   ├── shenzhen/  ...
│   ├── london/    ...
│   ├── new_york/  ...
│   ├── sao_paulo/ ...
│   └── cairo/     ...
└── dt_bench/                    # Warehouse digital twin testbed
    ├── layout/warehouse.json       (240 m x 160 m aisle network, 160 nodes, 436 edges)
    ├── config/intensity_*.yaml     (generator parameters, five perturbation levels)
    ├── seeds.txt                   (200-instance manifest)
    └── instances/i*/dt_*.json      (200 instance files, 40 per intensity level)
```

The public benchmarks can be downloaded with

```bash
bash data/public_benchmarks/download_all_public.sh
```

### Dataset sources and construction

| Component           | Source                                                                                   |
|---------------------|------------------------------------------------------------------------------------------|
| CVRPLIB-X           | http://vrp.atd-lab.inf.puc-rio.br/                                                       |
| Solomon             | https://www.sintef.no/projectweb/top/vrptw/solomon-benchmark/                            |
| Gehring & Homberger | https://www.sintef.no/projectweb/top/vrptw/homberger-benchmark/                          |
| Six-city OSRM graphs| OSM extracts (Geofabrik) processed through `osrm/osrm-backend:latest`                    |
| Diurnal multipliers | TomTom Traffic Index (5 cities) / Cairo Transport Authority congestion index            |
| DT-Bench            | Self-built warehouse digital-twin testbed released with the paper                        |

---

## Paper contributions covered

| Paper element           | Code / artefact                                                                     |
|-------------------------|-------------------------------------------------------------------------------------|
| Section 3.2 DAST-Bias   | `trans_dgl/encoder/dast_bias.py` (Table 2 lines 1 to 10)                            |
| Section 3.3 CTC         | `trans_dgl/calibration/ctc.py` (Table 3 lines 1 to 10, Eqs 14-20)                   |
| Section 3.4 Decoder     | `trans_dgl/decoder/risk_sensitive.py` (Eq 24)                                       |
| Section 3.5 Refinement  | `trans_dgl/refinement/local_search.py` (Proposition 5)                              |
| Table S12 CVaR-PPO      | `trans_dgl/training/cvar_ppo.py` (Eqs 25, 27, S1)                                   |
| Table 5 X-series gaps   | `scripts/reproduce_table5.sh`                                                       |
| Table 6 city gaps       | `scripts/reproduce_table6.sh`                                                       |
| Table 7 TW + DT-Bench   | `scripts/reproduce_table7.sh`                                                       |
| Table 8 Ablation        | `scripts/reproduce_table8.sh`                                                       |
| Table 9 Calibration     | `scripts/reproduce_table9.sh`                                                       |
| Table 10 Baselines      | `scripts/reproduce_table10.sh`                                                      |
| Table 11 Extrapolation  | `scripts/reproduce_table11.sh`                                                      |
| Table 12 Sparse/dense   | `scripts/reproduce_table12.sh`                                                      |
| Figures 7 to 12         | `scripts/reproduce_figures.sh`                                                      |
| S13-S15 Stat tests      | `scripts/statistical_tests.py`                                                      |

---

## Hardware

Tested on NVIDIA A100 (40 GB), Intel Xeon Platinum 8358 (32 cores), Ubuntu 22.04,
PyTorch 2.2.1 with CUDA 12.1. The reproduction scripts also run on a CPU-only
machine; only full training from scratch requires a GPU.

---

## Citation

If you use Trans-DGL or any of the released benchmarks, please cite the paper.

## License

Code: MIT License (see `LICENSE`).
Dataset artefacts: CC BY 4.0, except the public benchmarks which retain their
original licenses (CVRPLIB, Solomon, Gehring & Homberger, OSM / OSRM).
