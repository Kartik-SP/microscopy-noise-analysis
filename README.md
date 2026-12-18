# Microscopy Noise Analysis

A study on the impact of Gaussian noise and denoising techniques 
on fluorescence microscopy image reconstruction and nuclei segmentation.

## Objective

- Study the effect of increasing Gaussian noise on microscopy images.
- Compare Gaussian and Median filtering techniques.
- Evaluate image reconstruction using MSE.
- Evaluate segmentation consistency using IoU and DSC.
- Analyze performance across multiple microscopy depth slices.

## Dataset

The project uses the Cells3D dataset provided by scikit-image.

- Dataset shape: (60, 2, 256, 256)
- Channel 0: Cell membranes
- Channel 1: Cell nuclei
- Original data type: uint16
- Normalized intensity range: 0–255

## Methodology

1. Load and normalize microscopy images.
2. Introduce Gaussian noise at different standard deviations.
3. Apply Gaussian and Median filters.
4. Evaluate image reconstruction using MSE.
5. Generate binary masks using Otsu thresholding.
6. Calculate IoU and DSC against the reference mask.
7. Compare segmentation performance across multiple depth slices.

## Experimental Setup

| Parameter | Configuration |
|---|---|
| Noise Sigma | 10, 25, 50 |
| Random Seed | 45 |
| Gaussian Filter Sigma | 1 |
| Median Filter Size | 3 × 3 |
| Segmentation Method | Otsu Thresholding |
| Single-Slice Evaluation | Depth 35 |
| Multi-Slice Evaluation | Depths 10, 20, 30, 40, 50 |

## Results

### Experiment 1: Image Reconstruction (MSE)

| Noise Sigma | No Filter | Gaussian Filter | Median Filter |
|---|---:|---:|---:|
| 10 | 96.00 | **42.10** | 49.81 |
| 25 | 507.15 | **84.46** | 137.88 |
| 50 | 1681.05 | **259.73** | 399.96 |

Gaussian filtering achieved a maximum MSE reduction of 84.55%, 
compared to 76.21% for Median filtering.

![MSE Comparison](figures/mse_comparison.png)

![Percentage Reduction](figures/mse_percentage_reduction.png)

### Experiment 2: Nuclei Segmentation (IoU)

| Noise Sigma | No Filter | Gaussian Filter | Median Filter |
|---|---:|---:|---:|
| 10 | 0.7964 | **0.8706** | 0.8649 |
| 25 | 0.5586 | **0.8136** | 0.7654 |
| 50 | 0.4008 | **0.6569** | 0.5954 |

![IoU Comparison](figures/iou_comparison.png)

### Multi-Slice Evaluation (Mean IoU)

| Noise Sigma | No Filter | Gaussian Filter | Median Filter |
|---|---:|---:|---:|
| 10 | 0.5223 | **0.7273** | 0.6870 |
| 25 | 0.3659 | **0.5856** | 0.4888 |
| 50 | 0.2728 | **0.4212** | 0.3821 |

![Mean IoU](figures/mean_iou_error_bars.png)

![Depth-wise IoU Heatmaps](figures/depth_iou_heatmaps.png)

## Key Findings

- Increasing noise intensity increases reconstruction error 
  and reduces segmentation consistency.
- Both denoising techniques improve MSE and IoU under the 
  tested conditions.
- Gaussian filtering outperforms Median filtering across 
  the tested noise levels and depth slices.
- Segmentation performance varies considerably across 
  different microscopy depths.
- Lower reconstruction error alone does not guarantee 
  accurate biological segmentation.

## Limitations

- Only one biological sample is evaluated.
- A fixed random seed is used for quantitative experiments.
- The introduced Gaussian noise is synthetic.
- Reference masks are generated using Otsu thresholding 
  rather than manually annotated ground truth.

Therefore, the segmentation metrics measure consistency 
with the reference mask, not absolute biological accuracy.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- SciPy
- Scikit-image
- Google Colab

## Repository Structure

    microscopy-noise-analysis/
    ├── notebooks/
    ├── figures/
    ├── results/
    ├── README.md
    ├── requirements.txt
    └── LICENSE

## How to Run

1. Open the notebook in the notebooks folder using Google Colab.
2. Run all the cells.
3. Review the experimental results and generated visualizations.

## Future Work

- Evaluate additional biological samples.
- Perform experiments with multiple random seeds.
- Investigate different microscopy noise models.
- Evaluate segmentation using manually annotated masks.
- Explore advanced denoising methods.

## References

- [Scikit-image Cells3D Dataset](https://scikit-image.org/docs/stable/api/skimage.data.html#skimage.data.cells3d)
- Otsu, N. (1979). A Threshold Selection Method from Gray-Level Histograms.
- [SciPy Image Processing Documentation](https://docs.scipy.org/doc/scipy/reference/ndimage.html)

## Author

Kartik Singh Panwar

## License

MIT License