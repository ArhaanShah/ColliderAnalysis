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
- **Initial Training Loss**: Approximately 0.9324
- **Final Training Loss**: Approximately 0.00076541
- **Initial Validation Loss**: Approximately 0.5706
- **Final Validation Loss**: Approximately 0.00068500

The training process shows a significant reduction in both training and validation loss, indicating that the autoencoder successfully learned to reconstruct the input features from the background data.

---

### Observation from Reconstruction Error vs. Invariant Mass Plot

Upon visual inspection of the 'Reconstruction Error vs. Invariant Mass (M_calculated)' scatter plot, we can observe the following:

*   **Background Events (outside Z-peak)**: The majority of the background events, particularly those with invariant masses significantly lower or higher than the Z-peak region (80-100 GeV/c^2), tend to have relatively low reconstruction errors. This is expected, as the autoencoder was trained on background-dominated data and thus learned to reconstruct these patterns effectively.

*   **Z-peak Region (80-100 GeV/c^2)**: Within the highlighted Z-peak region (80-100 GeV/c^2), there appears to be a noticeable increase in reconstruction errors compared to the surrounding background. This suggests that the features of events in this invariant mass range are less well-reconstructed by the autoencoder, which is a strong indicator that these events are anomalous relative to the background distribution it was trained on.

**Conclusion**: Events around the Z peak (80-100 GeV/c^2) exhibit higher reconstruction errors. This observation is consistent with the hypothesis that Z-boson decay events, which are signal events, are anomalies with respect to the background processes on which the autoencoder was trained. This higher reconstruction error can be used as a metric to distinguish potential signal events from background.

---

### Anomaly Thresholding and Significance Improvement

We have successfully applied an anomaly threshold based on the reconstruction error to enhance signal selection and improve significance.

**1. ROC Curve and AUC Score:**
   - **ROC AUC Score**: `0.7528`
   - This score indicates that the autoencoder's reconstruction error has a moderate ability to distinguish between signal (Z-peak events) and background events.

**2. Significance Before Anomaly Thresholding:**
   - **Initial Signal Events (S)**: `13889`
   - **Initial Background Events (B)**: `7846`
   - **Initial Significance (S/sqrt(B))**: `156.8003`

**3. Significance After Applying Optimal Anomaly Threshold:**
   - **Optimal Anomaly Threshold**: `0.001046`
   - This threshold was chosen to maximize the S/sqrt(B) ratio.
   - **Signal Events (S) after filtering**: `10146`
   - **Background Events (B) after filtering**: `2448`
   - **Maximum Significance (S/sqrt(B))**: `205.0639`

**4. Improvement:**

   By applying the optimal anomaly threshold, we observed a significant improvement in the signal-to-background ratio, leading to an increase in significance from `156.8003` to `205.0639`. This demonstrates the effectiveness of using the autoencoder's reconstruction error as an anomaly score to better isolate signal events from the background.