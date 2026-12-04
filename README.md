# Microscopy Noise Analysis

An experimental study investigating the impact of Gaussian noise and denoising techniques on fluorescence microscopy image segmentation.

## Research Objective

To investigate how different levels of Gaussian noise affect microscopy image segmentation and evaluate the effectiveness of Gaussian and median filtering in improving segmentation consistency.

## Research Questions

- How does increasing Gaussian noise affect image segmentation?
- Which denoising technique better preserves segmentation consistency?
- How robust are threshold-based segmentation techniques under noisy imaging conditions?

## Methodology

1. Load fluorescence microscopy images.
2. Normalize image intensities.
3. Introduce controlled levels of Gaussian noise.
4. Apply Gaussian and median filters.
5. Perform Otsu threshold-based segmentation.
6. Evaluate segmentation using IoU and Dice coefficient.
7. Compare and visualize experimental results.

## Dataset

The project uses the `cells3d` fluorescence microscopy dataset provided by scikit-image.

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- SciPy
- Scikit-image

## Evaluation Metrics

- Intersection over Union (IoU)
- Dice coefficient

## Limitations

The segmentation mask generated from the original image is used as a reference rather than manually annotated biological ground truth.

## Project Status

Under development.

## License

MIT License.