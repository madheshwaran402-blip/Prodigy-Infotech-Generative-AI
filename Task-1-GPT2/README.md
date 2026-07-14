# 🤖 Custom GPT-2 Chatbot using Hugging Face

A Generative AI chatbot built by fine-tuning GPT-2 on a custom dataset using the Hugging Face Transformers library and PyTorch.

---

## 📌 Project Overview

This project demonstrates how to:

- Prepare a custom text dataset
- Tokenize the dataset
- Fine-tune GPT-2
- Save the trained model
- Build a terminal-based chatbot
- Generate AI responses from the trained model

---

## 🛠 Technologies Used

- Python 3.11
- Hugging Face Transformers
- PyTorch
- Datasets
- Tokenizers
- VS Code

---

## 📂 Project Structure

```
Task1_GPT2/
│
├── dataset/
├── model/
├── decode_demo.py
├── chat.py
├── prepare_dataset.py
├── tokenizer_demo.py
├── train.py
├── requirements.txt
└── README.md
```

---

## ⚙ Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Task1_GPT2.git
```

Go to project folder

```bash
cd Task1_GPT2
```

Create virtual environment

```bash
python -m venv genai_env
```

Activate

Windows

```bash
genai_env\Scripts\activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## 🚀 Run Dataset Preparation

```bash
python prepare_dataset.py
```

---

## 🚀 Train GPT-2

```bash
python train.py
```

---

## 🚀 Test Tokenizer

```bash
python tokenizer_demo.py
```

---

## 🚀 Start Chatbot

```bash
python chat.py
```

Example

```
You: Hello
GPT-2: Hello! How can I help you today?

You: Tell me about AI
GPT-2: Artificial Intelligence enables machines to learn and solve problems...
```

---

## 📚 Learning Outcomes

- Natural Language Processing
- Transformer Models
- GPT-2 Fine-Tuning
- Tokenization
- Text Generation
- Model Training using Hugging Face

---

## Future Improvements

- Better dataset
- Longer training
- Web interface using Streamlit
- GPU training
- Deploy as an API

---

## Author

**Madheshwaran M**

B.E Electronics Engineering (VLSI Design & Technology)

PSNA College of Engineering and Technology

Interested in Generative AI, VLSI and Embedded Systems.
