# FL-AD-MSA: Federated Learning Framework with Attention-Augmented Isolation Forest for Microservice Anomaly Detection

## Overview
FL-AD-MSA is a novel federated learning framework that combines an engineered **Attention-Augmented Isolation Forest (A-IsoForest)** for real-time anomaly detection in distributed Kubernetes microservice architectures. It addresses privacy constraints in multi-tenant environments by keeping telemetry local while capturing inter-service dependencies via attention mechanisms.

**Key Features:**
- Privacy-preserving federated learning (Flower + FedAvg)
- A-IsoForest: Isolation Forest with learned inter-service attention from Jaeger call graphs
- Supports Prometheus metrics, Jaeger traces, and Fluentd logs
- Evaluated on Alibaba Cluster Trace + custom fault-injection data
- Strong focus on AUC-PR for imbalanced anomaly detection

## Repository Structure
<<<<<<< HEAD
=======
```
FL-AD-MSA/
├── notebooks/              # Jupyter notebooks for baselines and A-IsoForest
├── src/                    # Core implementation (A-IsoForest, FL client/server)
├── data/                   # Preprocessing scripts (Alibaba trace + fault injection)
├── results/                # Saved models, metrics, plots
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation
```bash
pip install -r requirements.txt
```

## Quick Start
1. Preprocess data: `python src/preprocess.py`
2. Train baselines: See `notebooks/baselines.ipynb`
3. Train FL-AD-MSA: `python src/train_fl.py`
4. Evaluate: `notebooks/evaluation.ipynb`

## Reproducibility
- Python 3.11+
- Fixed seed: `42`
- Full requirements frozen via `pip freeze`
- Zenodo DOI: (to be added)
- Kaggle/Colab notebooks for cross-validation

## Citation
```bibtex
@misc{fl-ad-msa2026,
  title = {FL-AD-MSA: A Federated Learning Framework with an Engineered Isolation-Forest-Attention Hybrid for Real-Time Anomaly Detection in Distributed Microservice Architectures},
  author = {Anon O. Researcher},
  year = {2026},
  publisher = {GitHub},
  howpublished = {\url{https://github.com/L-exjr/FL-AD-MSA}}
}
```

## License
MIT License

## Contact
KNUST Department of Computer Science
>>>>>>> 30b45f4 (Initial commit: README + requirements for FL-AD-MSA)
