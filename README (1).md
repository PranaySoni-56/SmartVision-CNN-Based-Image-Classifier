# 🧠 SmartVision: CNN-Based Image Classifier

**SmartVision** is a deep learning project built using **TensorFlow/Keras** that classifies images using a Convolutional Neural Network (CNN).  
It covers every stage from data preprocessing to model prediction and visualization, showcasing the power of CNNs in image recognition tasks.

---

## 🚀 Project Overview
This project aims to develop a CNN model that can accurately distinguish between two image categories (binary classification).  
The dataset is preprocessed using Keras’ `ImageDataGenerator` for normalization and data augmentation to improve model generalization.

---

## 🧩 Workflow
1. **Data Preprocessing**
   - Applied rescaling (`1./255`)
   - Performed augmentation (shear, zoom, horizontal flip)
   - Loaded training and testing data from directories

2. **Model Architecture**
   - **Conv2D**: 32 filters, 3×3 kernel, ReLU activation  
   - **MaxPooling2D**: 2×2 pool size  
   - **Conv2D** (second layer) + **MaxPooling2D**  
   - **Flatten** layer for feature extraction  
   - **Dense Layer**: 128 neurons, ReLU activation  
   - **Output Layer**: 1 neuron with Sigmoid activation  

3. **Model Compilation & Training**
   - Optimizer: **Adam**  
   - Loss: **Binary Crossentropy**  
   - Metric: **Accuracy**  
   - Trained using augmented images for multiple epochs  

4. **Evaluation**
   - Accuracy and loss curves visualized  
   - RMSE reported as **14.86**  
   - Model performance validated on unseen data  

5. **Prediction**
   - Model tested with single-image prediction for classification output

---

## 📊 Results
| Metric | Result |
|--------|---------|
| Training Accuracy | ~XX% |
| Validation Accuracy | ~XX% |
| RMSE | 14.86 |
| Model Type | Binary Image Classifier |

*Model shows consistent learning and strong visual feature extraction capability.*

---

## 🧠 Technologies Used
- **Python**
- **TensorFlow / Keras**
- **NumPy**, **Pandas**
- **Matplotlib**, **Seaborn**
- **Scikit-learn**

---

## 📂 Project Structure
```
SmartVision-Image-Classifier/
 ┣ 📜 Image_Classification_Project.ipynb
 ┣ 📜 README.md
 ┣ 📜 requirements.txt
 ┣ 📁 dataset/
 ┃ ┣ 📂 training_set/
 ┃ ┗ 📂 test_set/
 ┣ 📁 images/
 ┃ ┗ 📜 sample_prediction.png
 ┗ 📜 .gitignore
```

---

## ⚙️ Installation & Usage
1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/SmartVision-Image-Classifier.git
   cd SmartVision-Image-Classifier
   ```
2. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the notebook:
   ```bash
   jupyter notebook Image_Classification_Project.ipynb
   ```

---

## 📦 Requirements
```txt
tensorflow
numpy
pandas
matplotlib
seaborn
scikit-learn
```

---

## 🚧 Future Improvements
- Add **Transfer Learning** (ResNet, VGG16, MobileNet)
- Hyperparameter tuning for better accuracy
- Model deployment using **Streamlit** or **Flask**
- Add support for **multi-class classification**

---

## 👨‍💻 Author
**Pranay Soni**  
📧 [your-email@example.com](mailto:your-email@example.com)  
🔗 [LinkedIn](https://www.linkedin.com/in/yourprofile)  
🌐 [GitHub](https://github.com/yourusername)

---

⭐ **If you like this project, please give it a star!**
