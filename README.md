# RSVD-Based Image Compression

**B.Tech Project | Randomized Singular Value Decomposition (RSVD)**

This repository contains the implementation and experimental analysis of randomized singular value decomposition (RSVD) for efficient low-rank matrix approximation and image compression.

## Project Overview

Singular Value Decomposition (SVD) is a powerful technique for low-rank approximation, but computing the full decomposition can be computationally expensive for large matrices.

This project explores randomized SVD as an efficient alternative. It uses randomized range finding, oversampling, and power iterations to approximate dominant singular components while reducing computational requirements.

## Objectives

- Implement randomized SVD for image compression.
- Study the effect of target rank on reconstruction quality.
- Investigate oversampling and power iterations.
- Compare approximation accuracy and computational runtime.
- Evaluate compression using quantitative and visual measures.

## Methodology

The implementation explores the following steps:

1. Load and preprocess input images.
2. Represent images as matrices.
3. Compute low-rank approximations using randomized SVD.
4. Reconstruct images at different target ranks.
5. Evaluate reconstruction quality and compression performance.
6. Study the influence of power iterations and spectral decay.

## Experimental Evaluation

The experiments use the following evaluation measures:

- Relative Frobenius error
- Mean Squared Error (MSE)
- Peak Signal-to-Noise Ratio (PSNR)
- Compression ratio
- Computational runtime

### Image Compression Results

For the grayscale image experiment:

| Rank (k) | PSNR (dB) | Compression Ratio |
|---:|---:|---:|
| 10 | 20.6686 | 29.80× |
| 20 | 24.1401 | 14.90× |
| 50 | 32.4545 | 5.96× |
| 100 | 41.9976 | 2.98× |

The results illustrate the trade-off between reconstruction quality and compression ratio as the approximation rank increases.

## Repository Structure

```text
.
├── code/
├── plots/
├── results/
│   └── tables/
├── .gitignore
└── README.md
```

## Technologies Used

- Python
- NumPy
- Matplotlib
- PIL (Pillow)

## Future Work

- Extend experiments to larger image datasets.
- Explore alternative randomized sketching strategies.
- Investigate reconstruction-quality and computational-cost trade-offs.

## Author

**Rajeev Kumar**  
B.Tech, Mathematics and Computing  
Indian Institute of Technology Indore

[GitHub Repository](https://github.com/Rajeev-cpu/RSVD-Based-Image-Compression)
