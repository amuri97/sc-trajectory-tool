# scTraject: Single-Cell Trajectory Inference & Denoising Pipeline

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![Scanpy](https://img.shields.io/badge/Bioinformatics-Scanpy-green)
![Status](https://img.shields.io/badge/Status-Active_Development-orange)

## 🧬 Project Overview
**scTraject** is a computational pipeline designed to ingest, normalize, and analyze high-dimensional single-cell RNA sequencing (scRNA-seq) data. 

Specifically tailored for **regenerative tissue datasets** (e.g., limb regeneration models), this tool addresses the "sparsity problem" in raw count matrices using vectorized preprocessing steps before performing dimensionality reduction and trajectory inference.

## 🚀 Key Features
* **Vectorized QC:** Automated filtering of low-quality cells (high mitochondrial content) using NumPy broadcasting for memory efficiency.
* **Normalization Strategy:** Log-transformation and scaling to stabilize variance across heterogeneous cell populations.
* **Dimensionality Reduction:** Implementation of **PCA** (Principal Component Analysis) for feature selection and **t-SNE/UMAP** for manifold visualization.
* **Clustering:** Leiden graph-clustering to identify distinct cell-type sub-populations during dedifferentiation states.

## 🛠️ Technical Stack
* **Core Logic:** Python 3.9+
* **Data Structures:** Pandas, NumPy (Vectorized Operations)
* **Bioinformatics:** Scanpy, Anndata
* **Machine Learning:** Scikit-Learn (PCA, t-SNE)
* **Visualization:** Matplotlib, Seaborn

## 📊 Pipeline Architecture
The analysis workflow follows a standard rigorous biological computing path:

1.  **Ingestion:** Loading `.h5ad` or `.mtx` raw count matrices.
2.  **Quality Control (QC):**
    * Filter cells with < 200 genes.
    * Filter genes expressed in < 3 cells.
    * Mitochondrial gene percentage calculation.
3.  **Preprocessing:**
    * Total-count normalization (CPM).
    * Log1p transformation.
    * Highly Variable Gene (HVG) selection.
4.  **Analysis:**
    * Principal Component Analysis (PCA).
    * Neighborhood Graph construction.
    * Uniform Manifold Approximation and Projection (UMAP).

## 💻 Installation & Usage

```bash
# Clone the repository
git clone [https://github.com/amuri97/sc-trajectory-tool.git](https://github.com/amuri97/sc-trajectory-tool.git)

# Navigate to directory
cd sc-trajectory-tool

# Install dependencies
pip install -r requirements.txt

## 📉 Example Visualization (Placeholder)
(Coming Soon: t-SNE projection of dedifferentiating muscle cells)

## 🔮 Future Roadmap
    * Integration of RNA Velocity (scVelo) to predict future cell states.

    * Interactive dashboard deployment using React.js for real-time biomarker filtering.

Author: Amith Murikinati | MSc, Cellular & Molecular Medicine