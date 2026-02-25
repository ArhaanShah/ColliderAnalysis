### Autoencoder Setup and Training

**Model Architecture:**
- **Input Layer**: 6 units (corresponding to `pt1`, `eta1`, `phi1`, `pt2`, `eta2`, `phi2`)
- **Encoder Hidden Layer**: 32 units, ReLU activation
- **Bottleneck Layer**: 8 units, ReLU activation
- **Decoder Hidden Layer**: 32 units, ReLU activation
- **Output Layer**: 6 units (reconstructing the input features), linear activation

**Compilation Details:**
- **Optimizer**: Adam
- **Loss Function**: Mean Squared Error (MSE)

**Training Process:**
- The model was trained for 50 epochs.
- A batch size of 32 was used.
- The data was shuffled at each epoch.
- A validation split of 20% was used to monitor performance on unseen data.

**Training Results:**
- **Initial Training Loss**: Approximately 0.8016
- **Final Training Loss**: Approximately 0.000061829
- **Initial Validation Loss**: Approximately 0.3250
- **Final Validation Loss**: Approximately 0.00011838

The training process shows a significant reduction in both training and validation loss, indicating that the autoencoder successfully learned to reconstruct the input features from the background data.

---

### Anomaly Thresholding and Significance Improvement

We have successfully applied an anomaly threshold based on the reconstruction error to enhance signal selection and improve significance.

**1. ROC Curve and AUC Score:**
   - **ROC AUC Score**: `0.5895`
   - This score indicates that the autoencoder's reconstruction error has a moderate ability to distinguish between signal (Z-peak events) and background events.

**2. Significance & Applying Optimal Anomaly Threshold:**
   - **Number of calculated significances**: `19128`
   - **Number of calculated significances with B >= 10**: `19121`
   - **Optimal Threshold for S/root(S+B)**: `0.000010`
   - **Maximum Significance (S/root(S+B))**: `135.0420`
