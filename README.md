# Measuring How Circuit Depth Degrades Accuracy on IBM Quantum Hardware

A computational study of how circuit depth reduces result accuracy on real IBM quantum computers.

## Research question

How fast does accuracy fall as circuit depth grows? How does this change between a noiseless simulator and real hardware? How do two IBM machines compare? Which noise-reduction methods recover accuracy?

## Method

1. Build Qiskit circuits at growing depths.
2. Run each circuit on a noiseless simulator.
3. Run the same circuits on two IBM Quantum backends.
4. Measure the gap between simulator and hardware results.
5. Compare the two backends.
6. Apply noise-reduction methods and measure the recovery.
7. Analyze all data in Python and write the paper.

## Repository structure

```
.
├── circuits/        Circuit generation code
├── experiments/     Scripts that run jobs on simulator and hardware
├── data/
│   ├── raw/         Raw job results (never edited)
│   └── processed/   Cleaned data
├── analysis/        Notebooks and scripts for statistics and plots
├── figures/         Final plots for the paper
├── paper/           LaTeX source
├── requirements.txt
└── README.md
```

## Setup

```bash
git clone https://github.com/matsouka-maria/ibm-quantum-depth-noise.git
cd ibm-quantum-depth-noise
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Save your IBM Quantum API token in your environment. Never commit it.

```bash
export QISKIT_IBM_TOKEN="your-token-here"
```

## Usage

```bash
python experiments/run_simulator.py
python experiments/run_hardware.py --backend <backend_name>
python analysis/compare_backends.py
```

## Status

Work in progress. Results will appear here when the experiments finish.

## Reproducibility

All circuits, seeds, backend names, and job IDs are saved with the raw data. Anyone can re-run the analysis from `data/raw/`.

## Citation

Paper link will be added after the arXiv submission.

## Author

Maria Matsoukaa
Democritus University of Thrace (ΔΠΘ), Department of Computer Science
GitHub: [matsouka-maria](https://github.com/matsouka-maria)

## License

MIT
