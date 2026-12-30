# SDI-3D

Experiment code for **SDI-3D: Continuous Three-Dimensional Body--Brain Sleep Trajectories as Digital Biomarkers Derived from Single-Lead ECG**.

The repository is organized by the manuscript analysis workflow. See [code/README.md](code/README.md) for the code-to-experiment map and execution order.

## Code layout

- `code/01_core_model`: CNN/Transformer model, dataset preparation, training, testing, and inference adapter.
- `code/02_trajectory_features`: handcrafted trajectory biomarkers and learned eight-dimensional embeddings.
- `code/03_coordinate_validation`: PCA, sleep-stage distributions, and PSG cross-modal validation.
- `code/04_prediction_and_shap`: SDI-6 comparison, external transfer, and SHAP analyses.
- `code/05_phenotype_survival`: GMM phenotyping, clinical associations, forest plots, and SHHS survival analysis.
- `code/06_cpap`: paired BZ-CPAP treatment-response analysis.
- `code/07_case_figures`: individual Body--Brain trajectory illustrations.
- `code/08_optional_and_utilities`: exploratory analyses and figure-label utilities.

Clinical cohort data and model checkpoints are not included. Access to CFS, MESA, MrOS, and SHHS follows the National Sleep Research Resource data-use process.
