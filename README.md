# 🧠 Text Summarizer using T5 (Transformer Model)

A full-stack AI-powered web application that generates concise summaries from long dialogues using a fine-tuned **T5 Transformer model**. This project demonstrates end-to-end implementation—from model training to deployment using an API and web interface.

---

## 🚀 Features

* ✨ Summarizes long dialogues into short, meaningful text
* 🤖 Fine-tuned Transformer model for better accuracy
* ⚡ Fast API backend for real-time summarization
* 🌐 Simple UI for user interaction
* 🔍 Cleaned and preprocessed dataset for improved performance

---

## 🏗️ Tech Stack

### 🔹 Machine Learning

* Python
* PyTorch
* Hugging Face Transformers
* T5 (Text-to-Text Transfer Transformer)

### 🔹 Backend

* FastAPI
* Pydantic

### 🔹 Frontend

* HTML, CSS, JavaScript
* Jinja2 Templates

---

## 🧠 Model Details

* Model Used: **T5 (t5-small)**
* Framework: Hugging Face Transformers
* Training Dataset: **14,000 dialogue-summary records**
* Task: Abstractive Text Summarization

### 🔹 Training Highlights

* Tokenization using T5Tokenizer
* Input max length: 512 tokens
* Output max length: 150 tokens
* Beam search decoding for better summaries
* Trained for multiple epochs with evaluation

---

## ⚙️ Setup Instructions

### 1️⃣ Clone the repository

```bash
git clone https://github.com/your-username/text-summarizer.git
cd text-summarizer
```

---

### 2️⃣ Create virtual environment

```bash
python -m venv venv
venv\Scripts\activate   # Windows
```

---

### 3️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

---

### 4️⃣ Run the application

```bash
uvicorn app:app --reload
```

---

### 5️⃣ Open in browser

```
http://127.0.0.1:8000
```

---

## 📡 API Endpoint

### POST `/summarize/`

**Request:**

```json
{
  "dialogue": "Your long text here..."
}
```

**Response:**

```json
{
  "summary": "Generated summary..."
}
```

---

## 🧪 Example

**Input:**

```
A long conversation between two people...
```

**Output:**

```
A short summarized version of the conversation.
```

---

## 🔥 Key Learnings

* Implemented Transformer-based NLP model (T5)
* Learned fine-tuning techniques using Hugging Face
* Built REST APIs using FastAPI
* Integrated ML model with frontend UI
* Handled real-world issues like tokenization, padding, and deployment

---

## 📌 Future Improvements

* Improve model accuracy with larger datasets
* Add authentication & user history
* Deploy using Docker / Cloud
* Add multilingual summarization

---

## 🙌 Acknowledgements

* Hugging Face for transformer models
* PyTorch for deep learning framework

---

## 📬 Contact

If you have any suggestions or feedback, feel free to connect!

---

⭐ If you like this project, give it a star on GitHub!
