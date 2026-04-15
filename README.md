# Multimodal Speech Emotion Recognition

This project implements a multimodal speech emotion recognition system by combining both audio and text-based analysis. The goal is to improve emotion detection accuracy by leveraging multiple modalities.

🔧 Tech Stack
- Python
- Librosa
- Scikit-learn
- Sentence-BERT
- NumPy
- Google Colab

🚀 Features
- Audio feature extraction (MFCC, pitch, chroma, energy, etc.)
- Emotion classification using SVM
- Text-based emotion detection using Sentence-BERT
- Semantic matching between models
- Weighted fusion for improved accuracy

⚙️ How It Works
1. Input audio file is processed
2. Audio features are extracted using Librosa
3. Audio model predicts emotion
4. Semantic text is generated and converted into embeddings
5. Text model predicts emotion
6. Fusion combines both predictions for final output

📂 Important Note (Models & Files)
The trained models and some result files are stored in Google Drive due to size limitations.

👉 Please add the shared Google Drive folder to your Drive before running the notebook:
- Open the Drive link
- Click **“Add shortcut to Drive”**
- Mount Google Drive in Colab to access models and files

Without this step, the notebook may not run correctly.

📊 Result
The fusion model improves accuracy significantly compared to using only the audio model.

📌 Future Scope
- Real-time speech-to-text integration
- Use of deep learning models (CNN, LSTM)
- Deployment as a web application
