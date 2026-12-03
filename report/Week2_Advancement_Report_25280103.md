# Week 2 Advancement Report — Additional Methods and Techniques

**Student:** Rana Muhammad Hamza
**Roll number:** 25280103
**Project:** Data re-uploading and the Fourier spectrum of QNNs

## Overview

This separate Week 2 advancement extends the completed Week 2 simulator notebook without modifying it. It reuses the fixed Week 1/2 data and saved L=3 parallel QNN parameters, then evaluates four additional ideas: random Fourier features, polynomial ridge regression, input-scale spectral diagnostics, a quantum-fidelity-kernel classifier, and zero-noise extrapolation.

All results are simulator results. No IBM hardware result is claimed in this Week 2 advancement bundle.

## Methods

1. **Alternative classical regression:** integer Fourier features, 256 random Fourier features with ridge regularisation, and degree-3 polynomial ridge regression.
2. **Encoding-scale study:** the saved two-qubit parallel L=3 model is evaluated at input scales 0.50, 0.75, 1.00, 1.25, and 1.50. MSE, spectral entropy, effective mode count, and target-band spectral energy are measured.
3. **Quantum-fidelity kernel:** a two-qubit re-uploading feature map produces the kernel (K(x,x')=|\langle\psi(x)|\psi(x')\rangle|^2). A precomputed-kernel SVM is compared with RFF logistic regression and an RBF-SVM on a balanced 400-example spiral audit subset.
4. **Zero-noise extrapolation:** finite-shot Qiskit Aer simulations use depolarizing-noise scales 0.5×, 1×, and 2×. A linear intercept at zero noise is recorded as the ZNE estimate.

## Results

### Classical regression

| Method | Features/parameters | Grid MSE |
| --- | ---: | ---: |
| Integer Fourier |k| ≤ 3 | 49 | 1.68 × 10⁻²³ |
| Random Fourier features + ridge | 257 | 8.09 × 10⁻⁷ |
| Polynomial degree-3 + ridge | 10 | 6.30 × 10⁻² |

The integer Fourier basis is best for this deliberately periodic target because it contains the target frequencies directly. The RFF model is a strong approximate alternative, while the non-periodic polynomial model is substantially less suitable. The bootstrap 95% interval for the RFF-minus-integer-Fourier grid-MSE difference is [7.04 × 10⁻⁷, 9.18 × 10⁻⁷].

### Encoding-scale sensitivity

The lowest grid MSE in the tested scale sweep occurs at scale 0.75 (0.1469). At scale 1.0, all measured spectral energy lies inside the target band and the normalized spectral entropy is 0.186. Larger scales broaden the spectrum: at scale 1.5, target-band energy falls to 0.505 and MSE rises to 0.1939.

### Quantum-fidelity-kernel classification

| Method | Mean accuracy | Accuracy SD | Mean macro-F1 |
| --- | ---: | ---: | ---: |
| Quantum fidelity-kernel SVM | 0.6500 | 0.0220 | 0.6487 |
| RFF logistic | 0.6139 | 0.0428 | 0.6112 |
| RBF-SVM | 0.6028 | 0.0048 | 0.6007 |

On this fixed 400-example audit subset, the quantum-fidelity-kernel SVM is the strongest of the three methods. This is a small simulator comparison and is not evidence of a general quantum advantage.

### Zero-noise extrapolation

The raw finite-shot MSE averages are 0.1541 at 0.5× noise, 0.1522 at 1×, and 0.1459 at 2× for this small two-repeat sample. The linear ZNE intercept averages 0.1580 MSE. Because the sample is small and shot noise is stochastic, this run does not show a reliable ZNE improvement; the result is retained as a mitigation diagnostic rather than a claim of benefit.

## Limitations

- The additional experiments reuse one saved L=3 parallel parameter set for the scale and ZNE studies.
- The kernel comparison uses a 400-example audit subset and three stratified splits, not the full five-fold Week 2 classification protocol.
- ZNE uses a simple linear extrapolation and simulated depolarizing noise; it does not model IBM device-specific noise.
- No hardware execution is included in this Week 2 advancement.

## Files

The executable notebook is `notebooks/25280103_Week2_Advancement.ipynb`. All tables, figures, metadata, and the output README are in `outputs/week2Advancement/`.
