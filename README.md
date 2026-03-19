# Brain Tumor MRI Classification using Deep Learning

This project uses a Convolutional Neural Network (CNN) with MobileNetV2 transfer learning to classify brain MRI images into four categories:

- Glioma
- Meningioma
- Pituitary Tumor
- No Tumor

## Project Structure

brain_tumor
│
├── app
│   └── app.py
│
├── models
│   └── brain_tumor_final_model.h5
│
├── utils
│   └── predict.py
│
├── training
│   └── brain_tumor_training.ipynb

## Dataset

Dataset used for training:

https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset

Download the dataset and place it as:

dataset/
   ├── Training
   └── Testing

## Run the Application

Install dependencies:

pip install -r requirements.txt

Run the Streamlit app:

streamlit run app/app.py