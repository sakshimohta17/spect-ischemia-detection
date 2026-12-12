# Deep Learning Detection of Ischemia in SPECT Myocardial Perfusion Scans

**BENG 280C, UC San Diego (Spring 2026) · Flossie Zhang and Sakshi Mohta**
Poster presented at the Carnegie Mellon University Biomedical Engineering Forum 2026

**Live demo:** https://sakshim17-spect-mpi-classifier.hf.space

We trained convolutional neural networks (CNNs) to classify stress–rest SPECT myocardial perfusion imaging (MPI) studies as **normal** or **abnormal** (ischemia and/or infarction). We compared a ResNet18 model using transfer learning with a custom CNN trained from scratch. We used Grad-CAM to inspect which heart regions informed each prediction.

**Why it matters:** coronary artery disease (CAD) is a leading cause of death worldwide. SPECT MPI is a standard non-invasive test for it, but reading the scans depends on the person interpreting them. Artifacts can cause false positives, and subtle ischemia can be missed.

---

## Key results (32-study held-out test set)

| Model | Test accuracy |
|---|---|
| **ResNet18 (ImageNet transfer learning)** | **87.5%** |
| Custom CNN (trained from scratch) | 84.4% |

ResNet18, by class:

| Metric | Abnormal | Normal | Overall |
|---|---|---|---|
| Precision | 0.889 | 0.800 | |
| Recall | **0.960** (24 of 25) | 0.571 (4 of 7) | |
| F1-score | 0.923 | 0.667 | |
| Accuracy | | | 0.875 |
| Weighted F1 | | | 0.867 |
| Macro F1 | | | 0.795 |

- The model caught **24 of 25 abnormal studies** (96% recall). It is better at flagging disease than at clearing normal scans.
- Normal-case recall was lower (57.1%), so the model tends to over-predict "abnormal". With only 192 studies and a 150/42 class imbalance, the training and validation loss curves also showed overfitting.

<!-- Point these to your actual image files in results/ -->
![Confusion matrix](results/confusion_matrix.png)
![Training and validation loss](results/loss_curves.png)
![Grad-CAM example](results/gradcam_example.png)

*Grad-CAM heatmap for an abnormal case, predicted abnormal with probability 0.97.*

---

## Data

- **Source:** public Kaggle SPECT MPI dataset of 192 patient studies (stress and rest, Tc-99m)
- **Labels:** 150 CAD (abnormal: ischemia and/or infarction) and 42 non-CAD (normal: no perfusion defect)
- **Split:**

| Set | Studies | Abnormal | Normal |
|---|---|---|---|
| Train | 128 | 100 | 28 |
| Validation | 32 | 25 | 7 |
| Test | 32 | 25 | 7 |

The dataset is **not included** in this repository. Download it from Kaggle and place it in `data/`. See `data/README.md`.

## Methods

1. **Preprocessing:** resized images to 224 × 224, normalized intensity, and applied data augmentation.
2. **Models:**
   - **Custom CNN** trained from scratch as a baseline.
   - **ResNet18** pretrained on ImageNet, with the final fully connected layer replaced for 2 classes.
3. **Training:** class-weighted cross-entropy loss, Adam optimizer, learning rate 1e-4, batch size 16, 20 epochs.
4. **Evaluation:** accuracy, precision, recall, F1, confusion matrix and loss curves on the held-out test set.
5. **Interpretability:** Grad-CAM heatmaps from the final convolutional layer show which perfusion regions drove each prediction.

## Repository structure

```
SPECT_MPI_Project/
├── cnn_pipeline_spect_mpi.py      # data loading, training and evaluation
├── Grad-Cam.py                    # Grad-CAM heatmaps
├── app.py                         # Gradio demo app
├── data/                          # dataset goes here (not included)
├── results/                       # figures and metrics
├── results_custom_cnn_sampler/    # custom CNN runs
├── results_resnet18/              # ResNet18 runs
├── results_resnet18_epoch20/      # final 20-epoch ResNet18 run
└── requirements.txt
```

## How to run

```bash
git clone https://github.com/flossie1209/SPECT_MPI_Project.git
cd SPECT_MPI_Project
pip install -r requirements.txt

# train and evaluate
python cnn_pipeline_spect_mpi.py

# generate Grad-CAM heatmaps
python Grad-Cam.py

# run the demo locally
python app.py
```

## Tools

Python · PyTorch · torchvision · scikit-learn · OpenCV · NumPy · Matplotlib · Gradio · Hugging Face Spaces

## Limitations and next steps

- Small, single-source, imbalanced dataset (192 studies)
- Validate externally on larger, multi-center data across hospitals and scanners
- Separate ischemia from infarction, and localize defects to specific coronary vessels
- Explore explainability methods beyond Grad-CAM

## Authors

- **Flossie Zhang:** [add your contributions]
- **Sakshi Mohta:** [add your contributions, e.g. ResNet18 transfer learning, Grad-CAM analysis, evaluation, Hugging Face demo]

## Citation

Zhang, F., & Mohta, S. (2026). *CNN-based automated ischemia detection for improved CAD diagnosis using SPECT MPI.* Poster, Carnegie Mellon University Biomedical Engineering Forum.

## License

For research and educational use only. This is not a medical device and must not be used for clinical diagnosis. Please contact the authors before any commercial use.
