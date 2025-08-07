# Facial Stress Detection System

A deep learning system that detects stress levels from facial images using ResNet50 and Vision Transformer (ViT) features with Extreme Learning Machine (ELM) classification.

## Features

- Real-time stress level prediction (0-1 scale)
- Face detection with OpenCV Haar Cascades
- Hybrid ResNet50 + ViT feature extraction
- Simple GUI for image selection
(So please download images each also for taking demo test of stress detection)

facial-stress-detection/
├── models/          # From Google Drive
│   ├── resnet50_features/
│   └── vit_features/
    ├── elm_weights-001.npz
├── features/             # From Google Drive
│   ├── scaler_mean.npy
│   └── scaler_scale.npy
   # From Google Drive
├── webcam.py       # Your main code
├── test_images/          # (Optional) Add sample images here
└── requirements.txt
## ACCESS
please access all models files from the following drive link-"(https://drive.google.com/drive/folders/1Q0PVHR_ZiwuQWHyzwFUEKLNsnOqKtmY7?usp=drive_link")
(due to size limit, couldn't upload it on github)
