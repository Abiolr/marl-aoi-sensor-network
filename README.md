# Decentralized MARL for AoI Optimization in Wireless IoT Networks

## Overview

Timely status updating is critical in wireless IoT monitoring systems, particularly for applications like wildfire detection where stale sensor readings degrade situational awareness. This project provides a fully decentralized Multi-Agent Reinforcement Learning (MARL) framework to minimize the Age of Information (AoI) in energy-constrained wireless sensor networks.

Each sensor acts as an independent tabular Q-learning agent, adapting its transmission policy based purely on local observations (battery state, transmission status, and capped AoI) without relying on centralized scheduling.

## Repository Structure

* **`MARL_AoI_Simulation.ipynb`**: The interactive Jupyter Notebook. This unified file contains the core simulation classes, training logic, baseline comparisons (Round Robin and Random Access), and plotting functions.

## Requirements

The simulation relies on standard Python libraries. To install the necessary dependencies, run:

```bash
pip install numpy matplotlib
```

