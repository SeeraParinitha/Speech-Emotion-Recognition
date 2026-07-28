# Speech Emotion Recognition using Deep Learning

## Overview

This project focuses on Speech Emotion Recognition (SER), a deep learning application that identifies human emotions from speech signals. By analyzing acoustic features extracted from audio recordings, the model classifies speech into different emotional categories. Speech Emotion Recognition has applications in human-computer interaction, virtual assistants, healthcare, customer service, and affective computing.

## Objectives

- Classify emotions from speech recordings.
- Extract meaningful acoustic features from audio signals.
- Train a deep learning model for emotion classification.
- Evaluate the model using standard performance metrics.
- Improve human-computer interaction through emotion-aware systems.

## Dataset

The project uses a labeled speech emotion dataset containing audio recordings of speakers expressing different emotions.

Example emotion classes include:

- Neutral
- Happy
- Sad
- Angry
- Fearful
- Disgust
- Surprise
- Calm

## Technologies Used

- Python
- Google Colab / Jupyter Notebook
- TensorFlow / Keras
- Librosa
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## Project Workflow

1. Load speech emotion dataset
2. Audio preprocessing
3. Feature extraction (MFCCs and other acoustic features)
4. Data preprocessing and normalization
5. Train-test split
6. Model training
7. Model evaluation
8. Emotion prediction
9. Performance visualization

## Features Extracted

- MFCC (Mel-Frequency Cepstral Coefficients)
- Chroma Features
- Mel Spectrogram
- Zero Crossing Rate
- Root Mean Square (RMS) Energy
- Spectral Centroid

## Deep Learning Model

The project utilizes a deep learning model to learn emotional patterns from extracted speech features and classify audio samples into their respective emotion categories.

## Results

- Successfully extracted acoustic features from speech signals.
- Trained a deep learning model for emotion classification.
- Evaluated model performance using accuracy and confusion matrix.
- Predicted emotions from unseen speech samples.
- Demonstrated the feasibility of emotion recognition from speech.

## Project Structure

```
Speech-Emotion-Recognition/
│
├── Speech_Emotion_Recognition.ipynb
├── dataset/
├── models/
├── outputs/
├── README.md
└── requirements.txt
```

## How to Run

1. Clone the repository.

```bash
git clone https://github.com/SeeraParinitha/Speech-Emotion-Recognition.git
```

2. Install the required libraries.

```bash
pip install tensorflow librosa numpy pandas matplotlib scikit-learn
```

3. Open the notebook in Google Colab or Jupyter Notebook.

4. Run all cells sequentially.

## Future Scope

- Improve classification accuracy using transformer-based architectures.
- Support multilingual speech emotion recognition.
- Deploy the model as a web or mobile application.
- Enable real-time emotion detection from live audio streams.
- Integrate with conversational AI and virtual assistants.

## License

This project is developed for academic and educational purposes.
