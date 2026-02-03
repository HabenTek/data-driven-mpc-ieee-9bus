Data-Driven MPC for Voltage Regulation in IEEE 9-Bus Systems

This repository contains the implementation and experimental results for a data-driven Model Predictive Control (MPC) framework applied to secondary voltage control in power systems with high renewable penetration.
The work is based on an IEEE conference paper and focuses on real-time feasibility, robustness, and systematic weight tuning.

📌 Problem Motivation

High penetration of renewable energy sources (wind/solar) introduces:

fast variability,

forecast uncertainty,

degraded voltage regulation performance.

Traditional secondary voltage control schemes struggle to coordinate multi-input actions under actuator limits. This project investigates quadratic-program (QP) based MPC as a practical and scalable solution.

🧠 Technical Approach

System: IEEE 9-bus test system

States: Bus voltages (9 states)

Inputs: Generator active-power adjustments (3 inputs)

Key components:

Data-driven system identification
Linear state-space model identified from multiple pandapower scenarios using ridge-regularized least squares.

MPC formulation
Finite-horizon quadratic cost with state-tracking and control penalties.

Optimization
QP solved using CVXPY + OSQP, warm-started for real-time execution.

Evaluation
Baseline, renewable-variability, load-scaling, and fault-like scenarios.

📊 Results Highlights

All bus voltages converge to 1.0 p.u. within ~5 time steps

~85% reduction in overall voltage MSE compared to open loop

Smooth, bounded control actions (no chattering or saturation)

Median MPC solve time: ≈ 1–2 ms per step, demonstrating real-time feasibility

Sensitivity study on Q/R weights reveals clear performance–robustness trade-offs

🗂 Repository Structure
mpc-ieee9bus/
├── notebooks/
│   └── mpc_training.ipynb      # Main Jupyter notebook (training + evaluation)
├── figures/
│   ├── voltage_trajectories.png
│   ├── control_actions.png
│   └── mse_comparison.png
├── report/
│   └── ieee_paper.pdf          # Conference paper (optional)
├── requirements.txt
└── README.md

🚀 How to Run

Clone the repository:

git clone https://github.com/HabenTek/data-driven-mpc-ieee-9bus.git
cd data-driven-mpc-ieee-9bus


Install dependencies:

pip install -r requirements.txt


Open the notebook:

jupyter notebook notebooks/mpc_training.ipynb


The experiments were originally developed and executed in Google Colab, but can be run locally with the listed dependencies.

🛠 Tech Stack

Python

NumPy, SciPy

CVXPY

OSQP

pandapower

Matplotlib

Jupyter Notebook

📄 Paper

Title: Enhancing Grid Stability using Model Predictive Control in IEEE 9-Bus Systems with High Renewable Integration
Venue: IEEE Conference (accepted)

The code in this repository supports the modeling, control design, and experimental evaluation described in the paper
