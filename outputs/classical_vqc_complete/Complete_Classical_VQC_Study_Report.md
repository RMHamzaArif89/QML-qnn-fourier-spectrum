# Complete Classical and VQC Study — 25280103

## Dataset
The study generated 20,000 classical training examples and 5,000 held-out test examples from one multi-harmonic 2D target. The VQC used a deterministic 512-example training subset and 512-example test subset from the same distribution.

## Classical models
Three high-capacity classical models were trained: harmonic-8 Fourier ridge, a 256-128-64 deep MLP, and a 120-tree depth-18 random forest. Their complete metrics are in classical_model_results.csv.

## VQC study
The VQC sweep contains 120 trained models: four encodings, three structures, and layers 1–10. Each layer re-uploads the data. Gate coverage includes rx, ry, rz, h, x, y, z, s, t, sx, cx, cz, swap. Gate-ablation metrics are in vqc_gate_ablation_results.csv.

## Best result
The best VQC row is:
{'encoding': 'amplitude_style', 'structure': 'strongly_entangling', 'layers': 10, 'reuploading_repetitions': 10, 'trainable_parameters': 60, 'train_mse': 0.0406896167023401, 'test_mse': 0.0420753455036938, 'test_mae': 0.1626872667754921, 'test_r2': 0.434532243937487, 'optimizer_steps': 7, 'train_examples': 512, 'test_examples': 512}

The full final comparison is in final_classical_vs_vqc_comparison.csv. Figures are stored in figures/. All results are simulator results; this notebook does not claim IBM hardware performance.
