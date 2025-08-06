# Handwritten Sequence OCR

This repository implements three different approaches for recognizing sequences of handwritten digits (Task 4 from the AI Internship 1404 project) :contentReference[oaicite:4]{index=4}:

- **Method 1: Segmentation + Character Recognition**  
  Use classical image‐processing to segment each digit, then a CNN+RNN model to classify individual characters and assemble the full sequence.

- **Method 2: Encoder–Decoder CNN–RNN**  
  End-to-end sequence‐to‐sequence architecture with a CNN encoder and RNN decoder (with attention) to map input images directly to digit strings.

- **Method 3: CNN–BiLSTM with CTC Loss**  
  End-to-end CNN + bidirectional LSTM model trained using Connectionist Temporal Classification (CTC) loss for alignment‐free sequence recognition :contentReference[oaicite:5]{index=5}.

## Dataset

All methods use the ORAND-CAR dataset of handwritten digit sequences.  
Download and extract:

```bash
wget https://www.orand.cl/orand_car/ORAND-CAR-2014.tar.gz
tar -xzf ORAND-CAR-2014.tar.gz
