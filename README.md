# Speech-to-Text AI with Speaker Diarization and Sentiment Analysis

## Project Overview

An AI-powered speech analysis application that converts audio into text, distinguishes between speakers, analyzes sentiments, and generates conversation feedback using Large Language Models (LLMs).

The application provides an interactive Streamlit dashboard for audio processing, transcription results, sentiment visualization, and conversation analysis.

## Key Features

- Speech-to-text transcription using WhisperX
- Speaker diarization to distinguish different speakers
- Timestamp-based transcription
- WAV and MP3 audio file support
- Positive, negative, and neutral sentiment classification
- Speaker-wise sentiment visualization
- AI-generated conversation feedback using Groq
- CSV export of sentiment analysis results
- Interactive Streamlit dashboard

## Technologies Used

- Python
- WhisperX
- PyTorch and CUDA
- Pyannote Audio
- NLTK and VADER
- Pandas and NumPy
- Streamlit
- Matplotlib and Seaborn
- LangChain
- Groq API
- Hugging Face

## System Workflow

1. Upload an audio file.
2. Convert speech into text using WhisperX.
3. Align transcription with audio timestamps.
4. Identify different speakers using speaker diarization.
5. Perform sentiment analysis using VADER.
6. Generate conversation feedback using an LLM.
7. Display results through the Streamlit dashboard.

## Project Structure

- `app.py` - Streamlit dashboard
- `main.py` - Main audio processing pipeline
- `audio_to_text.py` - Audio transcription and speaker diarization
- `sentiment_analysis.py` - Sentiment scoring and classification
- `speaker_identification.py` - Speaker label mapping
- `feedback_generation.py` - LLM-based conversation feedback
- `requirements.txt` - Project dependencies
- `test.ipynb` - Experimental notebook

## Installation and Setup

### Prerequisites

- Python 3.10
- NVIDIA GPU with CUDA support
- FFmpeg
- Hugging Face access token
- Groq API key

### Step 1: Clone the Repository

```bash
git clone https://github.com/devaditisharma-09/Speech-To-Text-AI.git
cd Speech-To-Text-AI
```

### Step 2: Create a Virtual Environment

```bash
conda create -n speech-ai python=3.10
conda activate speech-ai
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
pip install matplotlib
```

### Step 4: Configure Environment Variables

Create a `.env` file in the project directory:

```env
HF_TOKEN=your_huggingface_token
groq_api_key=your_groq_api_key
```

Keep API credentials private and do not commit the .env file.

Ensure access to the required Hugging Face diarization models and install a CUDA-compatible PyTorch version.

### Step 5: Create the Upload Directory

```bash
mkdir uploaded_files
```

### Step 6: Run the Application

```bash
streamlit run app.py
```

Upload a WAV or MP3 audio file to begin analysis.

The default audio option requires a local sample audio file.

## Applications

- Meeting and conversation analysis
- Interview transcription
- Podcast analysis
- Speaker-wise sentiment analysis
- AI-assisted conversation review

## Current Limitations

- The current transcription implementation requires a CUDA-enabled GPU.
- Conversation feedback requires internet connectivity and API access.
- Transcription accuracy depends on audio quality.
- Sentiment classification may not accurately capture sarcasm or complex emotions.
- Speaker diarization distinguishes speakers but does not verify their real identities.

## Future Improvements

- CPU-based transcription support
- Real-time audio transcription
- Improved multilingual sentiment analysis
- Downloadable conversation reports
- Enhanced error handling

## Credits and License

The supplied project documentation references:
https://github.com/NextGenAIGuy/Speech-To-Text-Project

This project includes an Apache 2.0 license. Original attribution and applicable license notices should be retained.

