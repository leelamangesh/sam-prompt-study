# SAM prompt-type study

Code and results for the paper "How does the type of user prompt affect Segment Anything mask quality?" (Leela Mangesh Munagala, Technische Hochschule Deggendorf).

- `SAM_Prompt_Experiment.ipynb`: Google Colab (T4) notebook. SAM ViT-B, zero-shot, 200 Oxford-IIIT Pet test images, 8 prompt types, random seed 0.
- `results.csv`: per-image IoU and Dice (1,600 rows = 200 images x 8 prompts).
- `summary.csv`: mean/median/SD per prompt.
- `wilcoxon_iou.csv`, `wilcoxon_dice.csv`: paired Wilcoxon signed-rank tests with Holm correction (8 planned comparisons).

All numbers in the paper are computed from these files.
