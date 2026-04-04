# Image Processing — Mathematical Methods in Python

Two advanced image processing projects grounded in optimisation theory and PDEs, implemented from scratch in Python/NumPy.

---

## Projects

### 1. Poisson Image Editing

Seamlessly blends a region from a source image into a target image by solving a **Poisson PDE** with boundary conditions — preserving the local gradient structure of the source while matching the target's colour context at the boundary.

**Key idea:** Instead of copying pixel values directly (which creates visible seams), copy the *gradient field* from the source and reconstruct the image by solving:

$$\nabla^2 f = \nabla^2 g \quad \text{inside } \Omega, \qquad f = f^* \quad \text{on } \partial\Omega$$

where $g$ is the source patch, $f^*$ is the target image, and $\Omega$ is the region to blend.

The Laplacian operator is discretised on the pixel grid and the resulting sparse linear system is solved with `scipy.sparse.linalg.spsolve`.

**Notebook:** `notebooks/poisson_image_editing.ipynb`

---

### 2. Optimal Transport Colour Transfer

Transfers the colour palette from one image to another using **Gaussian Mixture Models (GMM)** and **optimal transport** (Wasserstein distance minimisation).

**Key idea:**
1. Fit a 5-component GMM to the RGB distribution of both source and target images.
2. Compute the optimal transport map between the two GMMs — the mapping that moves the source distribution to the target distribution with minimum expected squared distance.
3. Apply the transport map pixel-by-pixel to recolour the source image.

The method preserves the spatial structure of the source while adopting the colour statistics of the target, producing more natural results than histogram matching.

**Notebook:** `notebooks/optimal_transport_color_transfer.ipynb`

---

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook
```

Open either notebook in `notebooks/`. Both notebooks include inline example images and walk through the algorithm step by step.

---

## Tech Stack

- **NumPy / SciPy** — sparse linear algebra (`spsolve`), Gaussian distributions
- **scikit-learn** — Gaussian Mixture Models (`GaussianMixture`)
- **Matplotlib / Pillow** — image I/O and visualisation

---

## Mathematical Background

| Topic | Poisson Editing | Colour Transfer |
|-------|----------------|-----------------|
| Core equation | Poisson PDE with Dirichlet BC | Wasserstein-2 optimal transport |
| Discretisation | Finite differences on pixel grid | GMM parameter matching |
| Solver | Sparse direct (`scipy.sparse.linalg`) | Closed-form OT between Gaussians |
| Complexity | O(N) pixels via sparse solve | O(K²) GMM components |

---

## Background

Developed for the **Image Processing** course (3rd year, LMATE). The course focused on variational methods, PDE-based image models, and computational optimal transport.