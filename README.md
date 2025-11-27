# Plant Disease Detection using CNN & Image Processing

This project builds an intelligent system capable of detecting **Potato plant diseases** (Blight vs Healthy) using **Deep Learning (CNN)** and classical **Image Processing techniques** such as Thresholding, K-Means Clustering, and Edge Detection.

The model is trained using a custom dataset from Google Drive and implemented in Google Colab using TensorFlow/Keras.

---

## Features

### 1. Deep Learning (CNN-based Classification)
- Custom CNN model designed for 224×224 images  
- Data augmentation (rotation, zoom, shear, flip)
- Early stopping + ModelCheckpoint  
- Saves best model as: `best_model.h5`
- Predicts:
  - **Blight**
  - **Healthy**

### 2. Image Processing Techniques
After prediction, we apply:
- Thresholding  
- K-Means Clustering  
- Canny Edge Detection  
These help in analyzing infected regions visually.

### 3. Model Evaluation
- Training accuracy & loss plots  
- Validation accuracy & loss plots  
- Visualization of output predictions  


