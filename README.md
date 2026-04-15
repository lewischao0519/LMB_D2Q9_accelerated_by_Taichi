# 🌊 Taichi-LBM: GPU-Accelerated Fluid Dynamics & Plasma Research Framework

![Python Version](https://img.shields.io/badge/python-3.8+-blue.svg)
![Taichi Version](https://img.shields.io/badge/taichi-1.7+-green.svg)
![License](https://img.shields.io/badge/license-MIT-lightgrey.svg)

This repository hosts a high-performance 2D Lattice Boltzmann Method (LBM) simulation engine implemented in **Taichi Lang**. By leveraging GPU parallelism, this solver can simulate complex fluid behaviors—such as the classic Kármán vortex street—at massive scales within seconds.

This project serves as a research prototype for **Magnetic Plasma Confinement** and will be extended to include Magnetohydrodynamics (MHD) modules.

---

## ✨ Key Features

* **GPU Acceleration**: Built on TaichiLang, providing native GPU performance (CUDA/Vulkan) without the complexity of writing raw C++/CUDA kernels.
* **Modular Architecture**:
    * `config.py`: Physical parameters, Reynolds number ($Re$), and grid configurations.
    * `engine.py`: Core LBM evolution (Collision, Streaming, and Boundary conditions).
    * `geometry.py`: Manages complex boundaries and obstacle masks.
    * `main.py`: Orchestrates the simulation loop and handles data visualization.
* **Scientific Quantitative Analysis**: Supports real-time monitoring of Drag ($C_d$) and Lift ($C_l$) coefficients using the **Momentum Exchange Method**.
* **Cloud Ready**: Fully compatible with Kaggle and Google Colab (Headless mode) for automated .mp4 video generation.

---

## 🚀 Quick Start

### 1. Requirements
Ensure you have an NVIDIA GPU for optimal performance (though Taichi supports CPU fallback).
```bash
pip install taichi matplotlib
