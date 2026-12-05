# RSVD-Based Image Compression

An implementation and experimental study of **Randomized Singular Value Decomposition (RSVD)** for low-rank image approximation and compression. This project explores how randomized algorithms can reduce the computational and storage requirements of classical SVD while maintaining reconstruction quality.

## 1. Project Overview

Singular Value Decomposition (SVD) is a fundamental matrix factorization technique used in dimensionality reduction, image compression, and low-rank approximation. However, computing the full SVD of a large matrix can be computationally expensive.

Randomized SVD (RSVD) addresses this problem by using random sampling to identify a lower-dimensional subspace that captures the dominant information in the original matrix.

This project implements RSVD for grayscale and RGB image-compression experiments and investigates the influence of important algorithmic parameters, including:

- Target rank (\(k\))
- Oversampling parameter (\(p\))
- Number of power iterations (\(q\))
- Singular-value decay patterns

The implementation also compares randomized approximations with classical SVD-based optimal low-rank approximation.

## 2. Objectives

The main objectives of this project are:

1. Understand and implement the mathematical foundations of Randomized SVD.
2. Apply low-rank matrix approximation to image compression.
3. Extend the method to RGB images by processing individual color channels.
4. Study the effect of oversampling on approximation accuracy.
5. Investigate how power iterations improve approximation quality.
6. Examine the effect of different singular-value decay patterns on RSVD performance.
7. Evaluate reconstruction quality using numerical error metrics and theoretical compression ratios.

## 3. Mathematical Background

### 3.1 Singular Value Decomposition

For a matrix \(A\in\mathbb{R}^{m\times n}\), its SVD is

\[
A=U\Sigma V^T
\]

where:

- \(U\) contains the left singular vectors.
- \(\Sigma\) is a diagonal matrix containing singular values.
- \(V^T\) contains the right singular vectors.

The rank-\(k\) approximation is

\[
A_k=U_k\Sigma_kV_k^T
\]

where only the largest \(k\) singular values and their corresponding singular vectors are retained.

According to the Eckart–Young–Mirsky theorem, this truncated SVD provides the best rank-\(k\) approximation under both the Frobenius norm and spectral norm.

### 3.2 Randomized Singular Value Decomposition

RSVD approximates the dominant subspace of a matrix using random sampling.

For a target rank \(k\) and oversampling parameter \(p\), define

\[
\ell=k+p
\]

The main steps are:

1. Generate a Gaussian random test matrix:

\[
\Omega\in\mathbb{R}^{n\times\ell}
\]

2. Form the randomized sketch:

\[
Y=A\Omega
\]

3. Compute an orthonormal basis using QR factorization:

\[
Y=QR
\]

4. Apply power iterations when required to improve the approximation of dominant singular directions. QR factorization is used during the iterations for numerical stability.

5. Form the compressed matrix:

\[
B=Q^TA
\]

6. Compute the SVD of the smaller matrix:

\[
B=\widetilde U\Sigma V^T
\]

7. Recover the approximate left singular vectors:

\[
U=Q\widetilde U
\]

8. Retain the leading \(k\) components:

\[
A_k\approx U_k\Sigma_kV_k^T
\]

This approach reduces the size of the matrix on which the final SVD is performed.

## 4. RGB Image Compression

RGB images contain three separate color channels:

- Red (R)
- Green (G)
- Blue (B)

For an RGB image represented by

\[
A\in\mathbb{R}^{m\times n\times 3},
\]

the image is separated into three matrices:

\[
A_R,\quad A_G,\quad A_B
\]

RSVD is independently applied to each channel:

\[
A_R\approx U_R\Sigma_RV_R^T
\]

\[
A_G\approx U_G\Sigma_GV_G^T
\]

\[
A_B\approx U_B\Sigma_BV_B^T
\]

The reconstructed channels are then combined to obtain the approximated RGB image.

### Implementation configuration

The uploaded RGB implementation uses the following configuration:

| Parameter | Value |
|---|---|
| Method | Gaussian Randomized SVD |
| Target ranks (\(k\)) | 10, 20, 50, 100, 500 |
| Oversampling (\(p\)) | 10 |
| Power iterations (\(q\)) | 1 |
| Sketch dimension (\(\ell\)) | \(k+p\) |
| Random seed | 123 |
| Orthogonalization | QR factorization |
| Image channels | R, G, B |

The input image is converted to RGB and normalized to the interval \([0,1]\). After reconstruction, pixel values are clipped to this interval before the evaluation metrics are calculated.

## 5. Evaluation Metrics

The reconstruction quality is evaluated using the following metrics.

### 5.1 Relative Frobenius Error

\[
E_{\mathrm{rel}}=
\frac{\|A-\widehat A\|_F}{\|A\|_F}
\]

A smaller relative error indicates a reconstruction closer to the original image.

### 5.2 Mean Squared Error

\[
MSE=
\frac{1}{N}\sum_{i=1}^{N}
(A_i-\widehat A_i)^2
\]

A smaller MSE indicates lower average squared reconstruction error.

### 5.3 Peak Signal-to-Noise Ratio

\[
PSNR=10\log_{10}
\left(\frac{MAX^2}{MSE}\right)
\]

For the normalized images used in the RGB implementation,

\[
MAX=1
\]

A higher PSNR generally indicates better reconstruction quality.

### 5.4 Theoretical Compression Ratio

For an RGB image, the original representation contains

\[
3mn
\]

values.

Using rank-\(k\) factorization for each of the three channels requires

\[
3k(m+n+1)
\]

values.

Therefore, the theoretical storage compression ratio is

\[
CR=
\frac{3mn}{3k(m+n+1)}
=
\frac{mn}{k(m+n+1)}
\]

This calculation considers the storage of the low-rank factors. It does not represent the actual size of an encoded image file, since file-format overhead, quantization, and entropy coding are not included.

## 6. Experimental Studies

In addition to image reconstruction, the project investigates the numerical behaviour of RSVD under different experimental conditions.

### 6.1 Effect of Oversampling

Oversampling increases the sketch dimension:

\[
\ell=k+p
\]

The experiment investigates how increasing \(p\) affects approximation accuracy and orthogonality.

The tested oversampling values include:

\[
p\in\{0,5,10,20,30\}
\]

The relative Frobenius error is used to evaluate approximation quality, while the orthogonality error is used to assess the computed basis.

### 6.2 Effect of Power Iterations

Power iterations help RSVD capture dominant singular directions more accurately, particularly when singular values decay slowly.

The experiments investigate different values of \(q\), using QR-based orthogonalization to maintain numerical stability.

The power iteration procedure repeatedly applies the matrix and its transpose to the sampled subspace.

### 6.3 Effect of Singular-Value Decay

The performance of RSVD depends on how rapidly the singular values of a matrix decrease.

Three synthetic spectral-decay models are considered:

**Exponential decay**

\[
\sigma_i=e^{-0.15(i-1)}
\]

**Polynomial decay**

\[
\sigma_i=i^{-1}
\]

**Slow decay**

\[
\sigma_i=i^{-0.1}
\]

The experiments compare randomized approximation errors against the optimal rank-\(k\) approximation obtained from classical SVD.

This helps investigate how spectral characteristics influence the accuracy of randomized low-rank approximation.

## 7. Technologies Used

- **Programming Language:** Python
- **Numerical Computing:** NumPy
- **Image Processing:** PIL (Pillow)
- **Visualization:** Matplotlib
- **Matrix Factorization:** NumPy SVD and QR factorization

## 8. Repository Structure

A suggested organization for the project is:

```text
RSVD-Based-Image-Compression/
│
├── README.md
│
├── images/
│   ├── original/
│   └── reconstructed/
│
├── src/
│   ├── RGB_compression_rsvd.py
│   └── compress_rsvd.py
│
├── experiments/
│   ├── oversampling_experiment.py
│   ├── power_iteration_experiment.py
│   └── spectral_decay_experiment.py
│
└── results/
    ├── figures/
    └── tables/
```

*The structure above is a suggested organization. Adjust filenames and folders to match the actual repository.*

## 9. Installation and Execution

### Requirements

Install the required Python libraries:

```bash
pip install numpy matplotlib pillow
```

### Run the RGB compression experiment

1. Clone the repository:

```bash
git clone https://github.com/Rajeev-cpu/RSVD-Based-Image-Compression.git
```

2. Move into the repository:

```bash
cd RSVD-Based-Image-Compression
```

3. Open the RGB compression script.

4. Update the image path in the script:

```python
image_path = "path/to/your/image.jpg"
```

5. Run the experiment:

```bash
python RGB_compression_rsvd.py
```

The script evaluates the selected ranks, prints the reconstruction metrics, and displays the original and reconstructed RGB images.

## 10. Results and Observations

The experiments are designed to examine the relationship between approximation accuracy, retained rank, and theoretical storage requirements.

The principal observations to investigate are:

- Increasing the target rank generally improves reconstruction quality but increases the number of retained factor values.
- Increasing the oversampling parameter can improve the quality of the sampled subspace.
- Power iterations can improve approximation accuracy by emphasizing dominant singular directions.
- The effectiveness of power iterations depends on the singular-value decay pattern.
- Different spectral-decay models can produce substantially different approximation behaviour.

Numerical results and reconstruction figures should be added to this section after running the corresponding scripts. The repository does not currently include verified numerical output for every experiment.

## 11. Limitations

- The RGB implementation applies RSVD independently to each color channel.
- The same random seed is used for all three channels in the current implementation.
- The reported compression ratio is theoretical and accounts only for low-rank factor storage.
- The implementation does not include image quantization or entropy coding.
- Runtime and memory requirements depend on image dimensions, target rank, and hardware.

## 12. Future Work

Possible extensions include:

- Compare classical SVD and RSVD across different image sizes.
- Investigate alternative randomized sampling strategies.
- Study the effect of independent random sketches for RGB channels.
- Explore adaptive rank selection based on retained singular-value energy.
- Evaluate actual compressed file sizes using quantization and entropy coding.
- Investigate the trade-off between reconstruction quality, runtime, and memory consumption.

## 13. References

1. N. Halko, P.-G. Martinsson, and J. A. Tropp, “Finding Structure with Randomness: Probabilistic Algorithms for Constructing Approximate Matrix Decompositions,” *SIAM Review*, vol. 53, no. 2, pp. 217–288, 2011.

2. G. H. Golub and C. F. Van Loan, *Matrix Computations*, 4th ed., Johns Hopkins University Press, 2013.

---

## Author

**Rajeev Kumar**

B.Tech. Mathematics and Computing  
Indian Institute of Technology Indore

GitHub: [Rajeev-cpu](https://github.com/Rajeev-cpu)

**Repository:** [RSVD-Based-Image-Compression](https://github.com/Rajeev-cpu/RSVD-Based-Image-Compression)
