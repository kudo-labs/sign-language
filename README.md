# BISINDO - Indonesian Sign Language Recognition

A Deep Learning project for recognizing and translating BISINDO (Bahasa Isyarat Indonesia) - Indonesian Sign Language.

## 📋 Description

This project aims to develop a Deep Learning model that can recognize and interpret BISINDO (Indonesian Sign Language) gestures in real-time. The goal is to bridge communication gaps between the deaf community and the general population in Indonesia.

## 🎯 Objectives

- Build a deep learning model for BISINDO gesture recognition
- Create a real-time sign language detection system
- Develop a dataset of BISINDO gestures
- Achieve high accuracy in sign language classification
- Enable real-time translation of sign language to text/speech

## ✨ Features

- [ ] Custom BISINDO dataset collection and preprocessing
- [ ] CNN-based gesture recognition model
- [ ] Real-time video processing with computer vision
- [ ] Hand landmark detection and tracking
- [ ] Multi-gesture sequence recognition
- [ ] Model training and evaluation pipeline
- [ ] Web/mobile application interface

## 🛠️ Tech Stack

- **Deep Learning Framework**: TensorFlow
- **Computer Vision**: OpenCV, MediaPipe
- **Dataset Management**: NumPy, Pandas
- **Model Architecture**: CNN, LSTM, or Transformer-based models
- **Backend**: Python, Flask/FastAPI
- **Frontend**: React/React Native (optional)

## 🚀 Installation

```bash
# Clone repository
git clone https://github.com/kudo-labs/sign-language.git

# Navigate to project directory
cd sing-language-bisindo

# Install uv (if not already installed)
curl -LsSf https://astral.sh/uv/install.sh | sh

# or use pip install
pip install uv # use pip3 if error

# sync dependencies if using pyproject.toml
uv sync
```

## 💻 Usage

```bash
# Train the model
uv run python train.py --config config/train_config.yaml

# Run inference
uv run python inference.py --model models/best_model.h5 --source webcam

# Start web application
uv run python app.py
```

## 📊 Model Architecture

The model uses a combination of:
- **CNN layers** for spatial feature extraction
- **LSTM/GRU layers** for temporal sequence modeling
- **Attention mechanism** for focusing on important features
- **MediaPipe** for hand landmark detection

## 📁 Project Structure

```
sing-language-bisindo/
├── data/               # Dataset directory
├── models/             # Trained models
├── notebooks/          # Jupyter notebooks for experimentation
├── src/                # Source code
│   ├── data/          # Data preprocessing
│   ├── models/        # Model architectures
│   ├── training/      # Training scripts
│   └── inference/     # Inference utilities
├── config/            # Configuration files
├── tests/             # Unit tests
└── requirements.txt   # Dependencies
```

## 📈 Dataset

The dataset consists of:
- BISINDO alphabet gestures (A-Z)
- Common words and phrases
- Dynamic gestures with temporal sequences
- Multiple subjects and lighting conditions

### Temporary Dataset Sources

For initial development and training, you can use these publicly available datasets:

1. **BISINDO Alphabet Dataset**
   - Source: [Kaggle - Alfabet BISINDO](https://www.kaggle.com/datasets/achmadnoer/alfabet-bisindo)
   - Description: Contains BISINDO alphabet gestures (A-Z)
   - Format: Image dataset

2. **BISINDO Sign Language Video Dataset**
   - Source: [Kaggle - BISINDO Bisindo Video Dataset](https://www.kaggle.com/datasets/rizkyyangpalsu/bisindo-video-dataset)
   - Description: Video-based BISINDO gestures
   - Format: MP4 videos

### Downloading Dataset

```bash
# Install Kaggle CLI
uv pip install kaggle

# Download BISINDO Alphabet Dataset
kaggle datasets download -d achmadnoer/alfabet-bisindo -p data/raw/

# Extract the dataset
unzip data/raw/alfabet-bisindo.zip -d data/raw/bisindo-alphabet/
```

**Note:** You'll need to set up your Kaggle API credentials. Follow [Kaggle API documentation](https://www.kaggle.com/docs/api) for setup instructions.

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -m 'Add new feature'`)
4. Push to the branch (`git push origin feature/new-feature`)
5. Open a Pull Request



---
Made with ❤️ for the Indonesian deaf community
