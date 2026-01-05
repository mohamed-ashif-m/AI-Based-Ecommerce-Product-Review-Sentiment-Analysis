# 🛍️ AI-Based E-commerce Product Review Sentiment Analysis

<div align="center">

![Python](https://img.shields.io/badge/Python-3.7+-blue.svg)
![Transformers](https://img.shields.io/badge/🤗-Transformers-yellow.svg)

**Automate customer feedback analysis with AI-powered sentiment classification**

[Features](#-features) • [How It Works](#-how-it-works) • [Installation](#-installation)  • [Model Details](#-model-details)

</div>

---

## 📋 Overview

This project leverages state-of-the-art Natural Language Processing (NLP) to automatically analyze product reviews and generate concise summaries of customer sentiment. By categorizing reviews as **positive**, **negative**, or **neutral**,A Layman can quickly understand customer feedback without manually reading thousands of reviews.

### 🎯 Key Objectives

- **Automated Sentiment Classification**: Categorize product reviews into positive, negative, or neutral sentiments
- **Intelligent Summary Generation**:  Create concise summaries that capture overall customer sentiment
- **Confidence-Based Analysis**: Use threshold-based classification to ensure accuracy
- **Scalable Solution**: Process large volumes of reviews efficiently

---

## ✨ Features

- 🤖 **Pre-trained Model**:  Utilizes Hugging Face's `distilbert-base-uncased-finetuned-sst-2-english` model
- 📊 **Three-tier Classification**: Positive, Negative, and Neutral sentiment categories
- 🎚️ **Confidence Threshold**: 0.65 confidence score threshold for accurate classification
- 📝 **Automatic Summarization**:  Generates overall sentiment summary based on review distribution
- ⚡ **Fast Processing**: Efficient pipeline for batch review analysis
- 🔧 **Easy Integration**: Simple API for seamless integration into existing systems

---

## 🔍 How It Works

### 1. **Data Input**
Review data is provided as a list of strings, where each string represents a customer review. 

```python
reviews = [
    "This product is amazing! Best purchase ever.",
    "Terrible quality, waste of money.",
    "It's okay, nothing special."
]
```

### 2. **Sentiment Analysis Pipeline**
The Hugging Face Transformers library processes each review through the sentiment analysis pipeline:

```
Review → DistilBERT Model → Sentiment Label + Confidence Score
```

### 3. **Classification Logic**
Reviews are classified based on confidence scores: 

| Sentiment | Criteria |
|-----------|----------|
| **POSITIVE** | Confidence score ≥ 0.65 for positive label |
| **NEGATIVE** | Confidence score ≥ 0.65 for negative label |
| **neutral** | Confidence score < 0.65 for both labels |

### 4. **Summary Generation**
The system calculates sentiment distribution and generates an overall summary:

- **Positive Dominant**: "Overall positive customer feedback"
- **Negative/Mixed Dominant**: "Mixed or negative customer feedback"

---

## 🚀 Installation

### Prerequisites
- Python 3.7 or higher
- pip package manager

### Setup

1. **Clone the repository**
```bash
git clone https://github.com/mohamed-ashif-m/AI-Based-Ecommerce-Product-Review-Sentiment-Analysis.git
cd AI-Based-Ecommerce-Product-Review-Sentiment-Analysis
```

2. **Install dependencies**
```bash
pip install transformers torch
```

---

## 🧠 Model Details

### Architecture
- **Model**: `distilbert-base-uncased-finetuned-sst-2-english`
- **Base Architecture**: DistilBERT (Distilled BERT)
- **Training Dataset**: SST-2 (Stanford Sentiment Treebank)
- **Framework**: Hugging Face Transformers

### Performance
- ✅ Lightweight and fast inference
- ✅ High accuracy on sentiment classification tasks
- ✅ Pre-trained on large-scale sentiment analysis datasets

---

## 📊 Use Cases

- **E-commerce Platforms**: Analyze product reviews at scale
- **Customer Service**:  Identify urgent negative feedback
- **Product Development**: Understand customer pain points
- **Marketing Analytics**: Measure customer satisfaction trends
- **Reputation Management**: Monitor brand sentiment

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. 

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 👤 Author

**Mohamed Ashif M**

- GitHub: [@mohamed-ashif-m](https://github.com/mohamed-ashif-m)

---

## 🙏 Acknowledgments

- [Hugging Face](https://huggingface.co/) for the Transformers library
- [DistilBERT](https://huggingface.co/distilbert-base-uncased-finetuned-sst-2-english) model developers
- Stanford NLP Group for the SST-2 dataset

---

<div align="center">


Made with ❤️ by Mohamed Ashif M

</div>
