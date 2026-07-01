# COMP1844 — Summer 2026 — Tutorial 07: Visualising Data with Heat Maps

### Overview

This laboratory session focuses on **Visualising Data with Heat Maps**. Students will build a small dataset of average monthly temperatures for cities from different climate zones and represent it as a **heat map** using **NumPy**, **pandas**, and **Matplotlib**. A **colour scale** is provided for guidance, and a user-defined **threshold value** controls which **base colours** are used to represent the temperatures.

---

## Repository structure

```
COMP1844-Su26-Tutorial07/
├── README.md
└── LaboratorySession7.pdf
```

---

## Prerequisites

- Python 3.x
- NumPy, pandas, matplotlib
- Completion of Tutorial 06 (Statistical Distributions — uniform & normal distributions, histograms, PDF)

---

## Tasks

### Task 1: Build the Dataset

Identify the **average monthly temperatures** of **three cities** of your choice and organise them as a dataset. The cities are expected to be from **different climate zones**.

Libraries:

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
```

### Task 2: Represent the Dataset with a Heat Map

Represent the dataset with a **heat map**, with the cities and the twelve months forming the two axes of the grid.

### Task 3: Provide a Colour Scale

Provide a **colour scale** (colour bar) alongside the heat map for guidance, so that colours can be mapped back to temperature values.

### Task 4: Apply a User-Defined Threshold

Allow the user to specify a **threshold value**. Based on this threshold value, use **different base colours** to represent the average monthly temperatures (for example, one colour scheme for values below the threshold and another for values at or above it).

---

## Getting Started

1. Create a new Jupyter notebook (Jupyter Notebook, JupyterLab, or VS Code).
2. Import the required libraries (`numpy`, `pandas`, `matplotlib.pyplot`).
3. Work through Tasks 1–4 in order — each task builds on the dataset created in Task 1.

---

## References

- [NumPy Documentation](https://numpy.org/doc/)
- [pandas Documentation](https://pandas.pydata.org/docs/)
- [Matplotlib Documentation](https://matplotlib.org/stable/contents.html)
- [Matplotlib — Creating annotated heatmaps](https://matplotlib.org/stable/gallery/images_contours_and_fields/image_annotated_heatmap.html)
- [Matplotlib — Colormaps](https://matplotlib.org/stable/tutorials/colors/colormaps.html)

---

## License

This lab session is part of the COMP1844 module at the University of Greenwich.

Laboratory Session 7 - Summer 2026
