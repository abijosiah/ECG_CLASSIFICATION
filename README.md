# 🫀 ECG Heartbeat Categorization: A Comparative Deep Learning Study

This repository contains a comprehensive analysis of various Neural Network architectures for classifying cardiac arrhythmias using the **MIT-BIH Arrhythmia Dataset**. 

[MIT-BIH Arrhythmia Dataset](https://www.kaggle.com/datasets/shayanfazeli/heartbeat)

## 🎯 Project Objective
The goal was to automate the detection of cardiac abnormalities from ECG signals by comparing four distinct architectures:
1. **Baseline DNN**: 3-layer fully connected network.
2. **CNN**: 1D convolutions for spatial feature extraction.
3. **BiLSTM**: Bidirectional Long Short-Term Memory for temporal dependencies.
4. **CNN+BiLSTM**: Hybrid CNN and BiLSTM
5. **CNN+BiLSTM+Self-Attention(Transformer)**: Hybrid CNN and BiLSTM and Self-Attention

## 📊 Performance Summary
- **Best Model:** CNN+BiLSTM
- **Key Metric:** Achieved an F1-Score of **[91.02%]** on the test set.
- **Optimization:** Utilized **PyTorch Lightning** for hardware acceleration and **Class Weighting** to handle severe imbalances in arrhythmia types.

## 🛠️ Methodology
* **Signal Normalization:** Scaling ECG lead II signals for neural network compatibility.
* **Architecture Comparison:** Evaluated the trade-off between the local feature extraction of CNNs and the sequential memory of BiLSTMs.
* **Accuracy:** Compared test and training losses, per-topic accuracy and F1-scores. 

```bash
📦 ECG-Heartbeat-Classification
├── 📄 README.md
├── 📄 requirements.txt
├── 📄 Dataset.py                 # PyTorch dataset class
├── 📓 Neural_Network_V2.ipynb    # Training & Evaluation
├── 📕 SC4001_Project_Report.pdf  # In-depth theoretical analysis and results.