# voice-command-recognition-system

This project trains a Convolutional Neural Network (CNN) on the [Mini Speech Commands dataset](http://storage.googleapis.com/download.tensorflow.org/data/mini_speech_commands.zip) to recognize simple voice commands like `yes`, `no`, `up`, `down`, etc.

## Features
- Loads and preprocesses audio data
- Converts waveforms to spectrograms
- Trains a CNN using TensorFlow/Keras
- Evaluates model performance
- Predicts custom audio samples

##  Files
- `model.ipynb` → main Colab notebook
- `audio.keras` → saved trained model (generated after training)

##  Requirements
```bash
pip install tensorflow matplotlib seaborn
