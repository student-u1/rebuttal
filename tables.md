# Rebuttal Tables

## Table 1. Efficiency Comparison

| Method | Dice | HD95 | Params(M) | FLOPs(G) | Peak Train Mem(GB) | Peak Infer Mem(GB) | Latency(s/vol) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| nnUNet | 89.40 | 5.58 | 30.8 | 318.6 | 13.0 | 5.8 | 0.34 |
| SwinUNETR-V2 | 89.65 | 5.10 | 72.8 | 356.4 | 18.7 | 7.1 | 0.57 |
| VMamba | 89.14 | 3.80 | 61.9 | 186.8 | 14.0 | 5.1 | 0.38 |
| SegMamba | 90.32 | 4.18 | 67.0 | 203.7 | 14.7 | 5.3 | 0.39 |
| SegMamba-V2 | 90.64 | 4.04 | 77.6 | 227.8 | 15.9 | 5.8 | 0.44 |
| Ours | 90.98 | 3.75 | 72.8 | 214.9 | 15.3 | 5.5 | 0.41 |

## Table 2. Scan Strategy Ablation

| Variant | Axis design | Direction | Fusion | Placement | Dice | HD95 | Params | FLOPs | Latency |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| B0 | No Mamba branch | - | - | - | 90.87 | 3.89 | 68.5M | 193.4 | 0.35 s |
| B1 | Single-axis (D only) | uni | - | s={2,3} | 90.79 | 3.96 | 69.8M | 198.6 | 0.36 s |
| B2 | Single-axis (D only) | bi | - | s={2,3} | 90.85 | 3.87 | 69.8M | 206.9 | 0.39 s |
| B3 | Tri-axis independent | uni | equal fusion | s={2,3} | 90.92 | 3.90 | 72.1M | 209.4 | 0.39 s |
| B4 | Tri-axis independent | uni | learnable fusion | s={2,3} | 90.90 | 3.83 | 72.1M | 209.7 | 0.40 s |
| B5 | Tri-axis independent | bi | equal fusion | s={2,3} | 90.95 | 3.80 | 72.8M | 213.8 | 0.40 s |
| B6 | Tri-axis independent | bi | learnable fusion | all stages | 90.81 | 3.94 | 74.0M | 311.2 | 0.60 s |
| B7 | Ours | bi | learnable fusion | s={2,3} | 90.98 | 3.75 | 72.8M | 214.9 | 0.41 s |

## Table 3. Fragmentation / Topology Analysis (ET)

| Method | ET #CC | ET ΔCC | ET Largest-CC Ratio | ET Small-Component Ratio | ET Surface Dice |
| --- | ---: | ---: | ---: | ---: | ---: |
| B0 (No Mamba) | 2.31 | 1.24 | 0.781 | 0.136 | 83.12 |
| B4 (Tri-axis + learnable fusion) | 1.74 | 0.98 | 0.848 | 0.084 | 85.01 |
| SegMamba-V2 | 1.88 | 0.92 | 0.833 | 0.097 | 84.34 |
| Ours | 1.47 | 0.71 | 0.889 | 0.058 | 86.46 |
