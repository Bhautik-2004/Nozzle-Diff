# Nozzle Diff: Differentiable Physical Design

## Overview

Nozzle Diff is a deep learning-based optimization framework for designing fluid dynamically efficient nozzle geometries. This project leverages PyTorch's automatic differentiation capabilities to optimize nozzle shapes by incorporating real physics constraints including continuity equations, boundary layer friction, and manufacturing constraints.

The framework uses neural networks to parameterize nozzle geometry and gradient-based optimization to minimize drag while satisfying physical and manufacturing requirements.

## Key Features

- **Physics-Based Optimization**: Incorporates continuity equations, form drag, and realistic boundary layer friction models
- **Differentiable Design**: Uses PyTorch's autograd to enable gradient-based optimization of nozzle geometry
- **Manufacturing Constraints**: Enforces strict monotonicity to prevent unrealistic expansion sections
- **Interactive 3D Visualization**: Plotly-based interactive visualization of optimized nozzle geometries
- **Engineering Dashboard**: Matplotlib-based 2D plots showing geometry and velocity profiles
- **Production-Ready Models**: Trained on realistic fluid dynamics principles

## Repository Structure

```
Nozzle-Diff/
├── Nozzle_Diff.ipynb        # Main Jupyter notebook with implementation and experiments
├── nozzle.tex               # LaTeX document with technical details and analysis
├── nozzle.pdf               # Compiled PDF with technical documentation
├── plots/                   # Visualization outputs and analysis plots
├── stl/                     # 3D model files for manufacturing and visualization
└── README.md                # This file
```

## Files Description

### Nozzle_Diff.ipynb
The main Jupyter notebook containing:
- `UltimateRealNozzle` neural network module for nozzle parameterization
- Physics-based loss functions combining multiple physical constraints
- Optimization loop using gradient descent
- Visualization functions for engineering analysis
- Experimental results and performance metrics

### nozzle.tex
Comprehensive technical documentation including:
- Mathematical formulations of the optimization problem
- Detailed physics models (continuity, friction, drag)
- Engineering analysis and results
- Research methodology and findings

### nozzle.pdf
Compiled PDF version of the technical documentation. Contains the same detailed analysis, equations, and results as the LaTeX source in a formatted, ready-to-read document.

### plots/
Directory containing visualization outputs including:
- 2D cross-sectional geometry plots
- Velocity profile comparisons (initial vs optimized)
- Drag analysis and performance metrics
- Performance curves and optimization history
- Engineering dashboard visualizations

### stl/
Directory containing 3D model files in STL format for:
- CAD integration and manufacturing analysis
- 3D printing and physical prototyping
- Visualization in 3D modeling software
- Direct export to manufacturing pipelines

## Getting Started

### Requirements

- Python 3.8+
- PyTorch
- NumPy
- Matplotlib
- Plotly
- Jupyter

### Installation

1. Clone the repository:
```bash
git clone https://github.com/Bhautik-2004/Nozzle-Diff.git
cd Nozzle-Diff
```

2. Install dependencies:
```bash
pip install torch numpy matplotlib plotly jupyter
```

### Usage

1. Open the Jupyter notebook:
```bash
jupyter notebook Nozzle_Diff.ipynb
```

2. Run cells sequentially to:
   - Initialize the nozzle model
   - Define physics-based loss functions
   - Execute optimization loop
   - Visualize results with interactive 3D plots

## Technical Details

### Physics Model

The optimization framework incorporates:

- **Continuity Equation**: Q = A * v (mass conservation)
- **Form Drag**: Minimizes acceleration variance in velocity profile
- **Boundary Layer Friction**: Realistic skin friction drag using Cf = 0.005
- **Monotonicity Constraint**: Prevents expansion sections that violate manufacturing requirements

### Optimization Strategy

The nozzle shape is parameterized using a neural network with learnable radii parameters. The optimization minimizes a composite loss function combining:

- Form drag (acceleration-based penalty)
- Real friction drag (surface-based penalty)
- Manufacturing constraint (non-expansion penalty)

### Visualization

Two visualization modes:

- **Static 2D Dashboard**: Matplotlib plots for geometry cross-section and velocity profiles
- **Interactive 3D Model**: Plotly rendering of the full 3D nozzle geometry


## References

The mathematical formulations and physics models are documented in detail in `nozzle.tex`. For comprehensive technical details, equations, and analysis, please refer to the LaTeX document.
