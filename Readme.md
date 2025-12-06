# 📰 Fake News Detection System

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.0-green)](https://flask.palletsprojects.com/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.5-orange)](https://scikit-learn.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

A web-based machine learning application that detects fake news using Logistic Regression. The system extracts news content from URLs and provides instant authenticity analysis with confidence scores.

## ✨ Features

- **🔗 URL-Based Analysis**: Paste any news article URL for instant verification
- **🤖 ML-Powered Detection**: Uses Logistic Regression trained on author+title features
- **📊 Confidence Scoring**: Shows authenticity probability with visual indicators
- **🌐 Web Scraping**: Automatically extracts title, author, and content from news sites
- **📱 Responsive Interface**: Clean, modern UI that works on all devices
- **🔧 REST API**: Programmatic access for integration with other applications
- **⚡ Real-Time Results**: Get predictions in seconds with detailed explanations

## 🚀 Quick Start

### Prerequisites

- Python 3.9 or higher
- pip package manager

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/yourusername/fake-news-detector.git
cd fake-news-detector

2. **Create and activate virtual environment**

# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate

3. **Install dependencies**
pip install -r requirements.txt

### Running the application
python fake_news_app.py

### Project Structure
fake-news-detector/
├── fake_news_app.py                 # Main Flask application
├── fake_news_model.pkl              # Trained Logistic Regression model
├── vectorizer.pkl                   # TF-IDF vectorizer for text processing
├── requirements.txt                 # Python dependencies
├── Procfile                         # Heroku deployment configuration
├── README.md                        # This documentation
│
├── templates/                       # HTML templates
│   └── index.html                   # Main web interface
│
├── utils/                           # Utility modules
│   ├── __init__.py
│   ├── text_processor.py           # Text preprocessing functions
│   └── url_extractor.py            # URL content extraction
│
├── models/                          # Model training and prediction
│   ├── __init__.py
│   ├── train_model.py              # Model training script
│   └── predict_model.py            # Prediction functions
│
├── data/                           # Datasets
│   ├── raw/                        # Raw data files
│   └── processed/                  # Processed datasets
│
├── notebooks/                      # Jupyter notebooks
│   └── Fake_News_Detection.ipynb   # Model development notebook
│
├── tests/                          # Test files
│   ├── test_prediction.py          # Model testing
│   └── test_extraction.py          # URL extraction testing
│
└── scripts/                        # Helper scripts
    ├── save_vectorizer.py          # Save vectorizer
    └── setup_environment.sh        # Environment setup

```
