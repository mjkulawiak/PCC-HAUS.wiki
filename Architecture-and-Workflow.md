# Architecture and Workflow

PCC-HAUS consists of five core modules:
* **sectors**: Dedicated to data partitioning.
* **distance**: Dedicated to outlier detection.
* **pcd_io**: Handles file operations.
* **common_tools**: Contains shared utilities.
* **pcc-haus**: Serves as the command-line interface.

## Processing Pipeline
<p align="center">
<img width=75% alt="The processing pipeline of PCC-HAUS" src="https://github.com/user-attachments/assets/0bcf8784-209e-47ac-9b63-e8b76088745c" />
</p>

1. **Preprocessing**: The framework converts the initial point cloud into a set of smaller files. The size and dimensions of these files are optimized for direct input into the selected point cloud completion model. This stage includes Partitioning, Sampling, and Normalization.
2. **Point Cloud Completion**: The intermediate partitioned data is fed into a pre-installed completion model for inference.
3. **Postprocessing**: The framework combines the completion results into a single, consistent point cloud. This stage includes Registration, Merging, and Outlier removal.
