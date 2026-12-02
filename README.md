## Avanish Kumar Singh

Ph.D. candidate at **IIT Hyderabad** (graduating May 2027), working on **physics-informed machine learning and neural PDE solvers**.
I build ML surrogates that replace slow physics simulators (Schrödinger–Poisson, NEGF quantum transport, heat conduction), returning the converged solution in a fraction of a second, and I test them on data well outside their training range.

**Currently working on:** a thermal surrogate for 3D chip packaging with Google · operator learning (FNO, GNN) for quantum transport · RL-accelerated self-consistent solvers

### Try it live

| Demo | What it does |
|---|---|
| [GNN Potential Explorer](https://avanish-singh.github.io/gnn-explorer/) | An edge-aware message-passing GNN predicts the potential inside a double-gate MOSFET, running in your browser |
| [Double-Gate MOS Analyzer](https://mos-analyzer-pc9xqjekocovd2dfvg3fxc.streamlit.app/) | Ask a neural electrostatics solver questions in plain English; an LLM sets the simulation parameters through tool calling |
| [Codex Cartographer](https://codex-cartographer.onrender.com/) | Turns a codebase into an interactive 2D/3D atlas ([code](https://github.com/avanish-singh/codex-cartographer); the free host takes ~30 s to wake up) |

### Publications

- **Real Time Electrostatics of Double Gate FETs With Neural Networks**: *Advanced Theory and Simulations* (Wiley), 2025 · [DOI](https://doi.org/10.1002/adts.202500686)
- **Real Time Simulations of Advanced MOSFETs**: EUROSOI-ULIS 2026; under review at *Solid-State Electronics* · [preprint](https://doi.org/10.2139/ssrn.7398600)
- **Accurate and fast electrostatic simulation of double gate FETs using deep neural network**: IEEE EDTM 2024 · [DOI](https://doi.org/10.1109/EDTM58488.2024.10511954)

### Tools

Python · PyTorch · TensorFlow/Keras · XGBoost · Optuna · PINNs · FNO · GNNs · RL (PPO) · COMSOL · TCAD

Research code for my neural solvers is kept private; the demos above run the trained models.

[Website](https://avanish-singh.github.io) · [Google Scholar](https://scholar.google.com/citations?user=8dKXEyQAAAAJ) · [Email](mailto:ee22resch11004@iith.ac.in)
