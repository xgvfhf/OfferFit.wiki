OfferFit — AI-Powered ATS Matching System

ML Model Technical Overview

The project implements a transformer-based regression model for predicting ATS compatibility scores between resumes and job descriptions.

Base Model:
bert-base-uncased

Frameworks:
- PyTorch
- Hugging Face Transformers
- Scikit-learn
- NumPy
- Pandas

Training Parameters:
- Epochs: 3
- Batch Size: 4
- Learning Rate: 2e-5
- Weight Decay: 0.01
- Random Seed: 42

Training Environment:
- Google Colab
- NVIDIA T4 GPU
- CUDA Enabled

Evaluation Metrics:
- MAE: 20.6745
- RMSE: 24.4635
- R²: 0.0391

Implemented Features:
- ATS score regression
- Resume-job semantic matching
- Dataset preprocessing pipeline
- Hugging Face training pipeline
- GPU-based transformer training
- Automated validation metrics
- Model checkpoint saving

Planned Improvements:
- CrossEncoder architecture
- DeBERTa / RoBERTa experimentation
- Hyperparameter tuning
- Mixed precision training
- FastAPI deployment
- Real-time ATS scoring API
