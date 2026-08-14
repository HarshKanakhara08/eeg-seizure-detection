EEG SEIZURE DETECTION PROJECT
CNN–BiLSTM–Attention vs Feature-Engineered Approaches

Author: Harsh Kanakhara

---

PROJECT OVERVIEW

This project implements and compares three approaches for EEG-based seizure detection:

1. Proposed Model: CNN–BiLSTM–Attention (end-to-end deep learning)
2. Pipeline A: Feature-engineered (DWT + Entropy + Random Forest + CNN)
3. Pipeline B: Extended model (CNN + LSTM + Attention on engineered features)

---

DIRECTORY STRUCTURE

Root Directory:

├── eeg_project_/
│    implementation of proposed CNN–BiLSTM–Attention model

├── Primary_paper_implementation/
│   Pipeline A (feature-engineered approach)

├── primary_paper_implementation_extention(lstm)/
│   Pipeline B (extended hybrid model)

├── data/
│   EEG dataset (to be downloaded)

├── models/
│   Saved trained models

├── plots/
│   Output plots (accuracy, ROC, confusion matrix)

├── Src_Notebook_Code/
│   Main Jupyter Notebook for execution

├── Doc/
│   Final report (PDF)

├── Presentation/
│   Slides and handout

├── Sources/
│   Research papers and references

├── config.json
│   Configuration file

├── requirements.txt
│   Python dependencies

├── data.txt
│   Dataset download link

├── model.txt
│   Pretrained model link

├── history.pkl
│   Training history (optional)

---

SETUP INSTRUCTIONS

1. Install dependencies:
   pip install -r requirements.txt

2. Download dataset from data.txt

3. Place dataset inside:
   data/

4. (Optional) Download pretrained model from model.txt
   Place inside:
   models/

---

RUNNING THE PROJECT

1. Open notebook:
   jupyter notebook Src_Notebook_Code/

2. Run all cells sequentially

3. Ensure:

   * No execution errors
   * Outputs are generated
   * Cells run in order

---

CONFIGURATION

All parameters are controlled via config.json.

Key parameters include:

* target_len
* sampling frequency (fs)
* bandpass filter range
* learning_rate
* epochs
* batch_size
* model type

---

OUTPUTS

Generated outputs include:

* Accuracy and loss plots
* Confusion matrix
* ROC curve (AUC)
* Classification report

Saved in:
plots/

---

EVALUATION METRICS

* Accuracy
* Precision
* Recall
* F1-score
* ROC-AUC

---

DATASET

Bonn EEG Dataset
Binary classification: seizure vs non-seizure
Sampling rate: 173.61 Hz

Refer to data.txt for download.

---

LIBRARIES

TensorFlow, NumPy, Scikit-learn, PyWavelets

---

NOTES

* Dataset not included due to size constraints
* Ensure correct dataset path in config.json
* Results may vary depending on environment

---

SUBMISSION CONTENTS

* Executed notebook
* Report (Doc/)
* Presentation (Presentation/)
* Config file
* Requirements file
* Dataset and model links

---

END OF FILE
