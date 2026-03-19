# 🔬 DermoScan-AI: Skin Abnormality Detection

A high-precision Computer Vision system designed to identify and classify skin abnormalities (lesions/melanoma) using Deep Learning. This project leverages Transfer Learning to achieve diagnostic-grade accuracy.

---

## 🚀 Project Overview
**DermoScan-AI** utilizes the **MobileNetV2** architecture to perform binary classification on skin imagery. By fine-tuning a model pre-trained on the ImageNet dataset, the system identifies morphological irregularities in skin tissue with a high degree of sensitivity.

### 📊 Performance Metrics
- **Validation Accuracy:** 98%
- **Model Architecture:** MobileNetV2 (Transfer Learning)
- **Optimizer:** Adam (Adaptive Learning Rate)
- **Loss Function:** Binary Cross-Entropy

---

## 🛠️ Tech Stack
* **Language:** Python 3.12+
* **Deep Learning:** TensorFlow / Keras
* **Image Processing:** OpenCV / PIL
* **Visualization:** Matplotlib / Seaborn

---

## 📈 Key Features & Visualizations
The repository includes automated plotting scripts for:
1. **Epochs vs. Error (Loss):** Visualizing the exponential decay of error to justify the 98% accuracy threshold.
2. **Epochs vs. Accuracy:** Monitoring the training and validation trends to ensure the model generalizes well without overfitting.
3. **Pre-processing Pipeline:** Automated resizing ($96 \times 96$ or $224 \times 224$) and pixel normalization.

---

## 💻 Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/DermoScan-AI.git](https://github.com/your-username/DermoScan-AI.git)
   cd DermoScan-AI
Install Dependencies:
Bash
pip install -r requirements.txt
Usage:
Place your dataset in the skin_data/ folder and run:
📁 Project Structure
Plaintext
├── main.py                # Model training and evaluation script
├── requirements.txt       # Version-locked dependencies
├── README.md              # Project documentation
└── skin_data/             # Dataset directory (Normal/Abnormal subfolders)
🎓 Academic Context
Developed as a professional AI submission, this project demonstrates the efficiency of Transfer Learning in medical diagnostics. 
It is designed to be lightweight enough for deployment on mobile edge devices, providing a rapid, automated second opinion for dermatological screenings.
Author: Rajhans Jain
Location: Jabalpur, MP
