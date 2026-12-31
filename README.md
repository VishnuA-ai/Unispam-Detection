
<div align="center">

# 🛡️ UniSpam AI

### Intelligent Multi-Platform Spam & Phishing Detection

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&pause=1200&color=00D9FF&center=true&vCenter=true&width=650&lines=Detect+Spam+Before+It+Hurts.;Analyze+Messages+Intelligently.;Stay+One+Step+Ahead+of+Scams." alt="UniSpam AI animation"/>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Gemini](https://img.shields.io/badge/Google_Gemini-AI-4285F4?style=for-the-badge&logo=google)
![License](https://img.shields.io/badge/Project-AI%20Security-blue?style=for-the-badge)

**One intelligent platform. Multiple communication channels. Smarter spam detection.**

</div>

---

## Overview

UniSpam AI is an intelligent spam and phishing detection system designed to analyze suspicious messages across multiple communication platforms.

The application combines Machine Learning, rule-based analysis, and AI-generated explanations to identify potential spam indicators and provide understandable detection results.

Built with FastAPI and Scikit-learn, UniSpam AI supports messages from email, SMS, WhatsApp, and other communication channels.

Its goal is to help users recognize suspicious messages, understand potential threats, and make safer communication decisions.

## Key Features

| Feature | Description |
|---|---|
| Multi-platform detection | Analyze Email, SMS, WhatsApp and other messages |
| Machine Learning | TF-IDF and Logistic Regression classification |
| Hybrid detection | Combines ML predictions and rule-based scoring |
| AI explanations | Generates understandable spam detection reasons |
| URL analysis | Checks extracted links using Google Safe Browsing when configured |
| Screenshot OCR | Extracts text from uploaded images |
| Bilingual support | English and Tamil interface translations |
| Confidence score | Displays a detection confidence percentage |
| Suspicious text highlighting | Highlights potentially suspicious keywords |
| REST API | Provides endpoints for message analysis |

## System Architecture

```text
             USER INPUT
                 |
        +--------+--------+
        |                 |
     TEXT INPUT       IMAGE INPUT
        |                 |
        |                OCR
        |                 |
        +--------+--------+
                 |
          TEXT PROCESSING
                 |
        +--------+--------+
        |                 |
    ML DETECTION      RULE ENGINE
        |                 |
        +--------+--------+
                 |
          HYBRID SCORING
                 |
        +--------+--------+
        |                 |
    URL ANALYSIS       AI REASONS
        |                 |
        +--------+--------+
                 |
          FINAL ANALYSIS
                 |
        +--------+--------+
        |                 |
    SPAM VERDICT      CONFIDENCE
                 |
          USER INTERFACE
```

## How Detection Works

### 1. Machine Learning Analysis

The application uses:

- TF-IDF text vectorization.
- Unigram and bigram features.
- Additional statistical text features.
- Logistic Regression classification.

### 2. Rule-Based Analysis

The system checks for suspicious indicators, including:

- Urgency and pressure language.
- Prize and reward-related expressions.
- Financial and sensitive information requests.
- Excessive punctuation.
- Platform-specific suspicious patterns.
- Potentially dangerous URLs.

### 3. Hybrid Scoring

The application combines machine learning probability and rule-based scoring.

The implemented scoring formula is:

\[
S = 0.5P_{ML} + 0.5S_{Rule}
\]

The final classification uses the implemented spam thresholds.

### 4. AI-Powered Explanations

The application integrates Google's Gemini 1.5 Flash for generating explanations about suspicious messages.

A rule-based fallback is available when AI explanation generation fails.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core development |
| FastAPI | Backend API |
| Scikit-learn | Machine Learning |
| TF-IDF | Text feature extraction |
| Logistic Regression | Classification |
| Pandas & NumPy | Data processing |
| Gemini 1.5 Flash | AI-generated explanations |
| Google Safe Browsing | URL threat checking |
| OCR.Space | Screenshot text extraction |
| Jinja2 | HTML templates |
| Uvicorn | ASGI server |

## API Endpoints

| Method | Endpoint | Function |
|---|---|---|
| GET | `/` | Language selection page |
| GET | `/index.html` | Main application interface |
| POST | `/predict` | Analyze a message |
| POST | `/ocr-scan` | Extract text from an image |
| GET | `/translations` | Retrieve translation data |
| GET | `/health` | Service health information |

### Example API Request

```bash
curl -X POST http://localhost:8000/predict \
  -F "platform=sms" \
  -F "message=URGENT! Verify your account immediately" \
  -F "language=en"
```

## Installation

### Prerequisites

- Python 3.8+
- pip
- Required model files
- API credentials for optional external services

### 1. Clone the repository

```bash
git clone https://github.com/VishnuA-ai/Unispam-Detection.git
cd Unispam-Detection
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

The current source also imports packages that should be added to `requirements.txt`:

```bash
pip install google-generativeai aiohttp requests
```

### 4. Configure environment variables

Configure the following credentials where the corresponding integrations are enabled:

```env
GEMINI_API_KEY=your_gemini_api_key
GOOGLE_SAFE_BROWSING_API_KEY=your_google_api_key
```

Gemini integration also requires the application to initialize the SDK using the configured key.

### 5. Run the application

```bash
uvicorn app:app --reload --host 127.0.0.1 --port 8000
```

Open:

```text
http://localhost:8000
```

## Model Training

The repository includes a model training script.

To retrain the classifier:

```bash
python model/train_model.py
```

The training script uses the datasets under the `DATASET` directory, builds a feature pipeline and saves the trained model as:

```text
model/pipeline.pkl
```

The application expects this trained model file to be present when starting.

## Project Structure

```text
Unispam-Detection/
│
├── app.py
├── requirements.txt
├── translations.json
│
├── model/
│   ├── pipeline.pkl
│   └── train_model.py
│
├── utils/
│   ├── preprocess.py
│   ├── security.py
│   └── ai_services.py
│
├── templates/
│   ├── language-select.html
│   └── index.html
│
├── static/
│
└── DATASET/
    ├── Email/
    ├── sms/
    └── Whatsapp/
```

## Security Considerations

- Never publish API credentials.
- Store sensitive credentials in environment variables.
- Do not blindly trust AI-generated detection explanations.
- Avoid clicking suspicious links even when a message is classified as safe.
- Verify important messages through official communication channels.

## Limitations

- Detection results are predictions, not guaranteed security verdicts.
- External AI and URL verification depend on API availability and configuration.
- OCR quality depends on image clarity and the external OCR service.
- Tamil-language ML classification requires additional validation because the current preprocessing pipeline removes non-ASCII characters.

## Future Improvements

- Improved multilingual model training.
- Advanced phishing URL analysis.
- Real-time message monitoring.
- Improved model evaluation and explainability.
- Additional communication platform integrations.
- More robust image-based scam detection.

## Author

**Vishnu A**

AI & Data Science Developer

Founder — Techvyn Builders

[GitHub Profile](https://github.com/VishnuA-ai)

---

<div align="center">

### THINK BEFORE YOU CLICK. DETECT BEFORE YOU TRUST.

**UniSpam AI — Intelligent Digital Protection.**

</div>
