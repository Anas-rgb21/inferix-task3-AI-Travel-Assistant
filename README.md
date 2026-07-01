# Infrix Training - Week 3

## AI Knowledge Base Chatbot with NLP Pipeline

This project demonstrates building an AI-powered chatbot that combines traditional Natural Language Processing (NLP) techniques with Large Language Models (LLMs) through the Hugging Face Inference API.

The system processes user queries through a full NLP pipeline — text preprocessing, intent detection, named entity recognition, and TF-IDF based document retrieval — before generating intelligent responses using a Hugging Face-hosted language model.

---

## Project Structure

```text
Infrix-Training-Week-3
│
├── README.md
│
└── LLM_API
    │   app.py
    │   requirements.txt
    │   training_data.txt
    │
    ├── llm
    │   ├── generator.py
    │   ├── model.py
    │   └── prompt_builder.py
    │
    └── nlp
        ├── preprocess.py
        ├── tfidf.py
        ├── intent.py
        ├── ner.py
        └── pipeline.py
```

---

## Features

* Text preprocessing and cleaning
* TF-IDF based document retrieval
* Intent classification (Fees, Admission, Faculty, Program, General)
* Named Entity Recognition (NER) using spaCy
* Prompt engineering and context-aware prompt construction
* Integration with Hugging Face Inference API
* Streamlit-based chat interface
* Modular architecture for easy extension

---

## Workflow

```text
User Query
    │
    ▼
Text Preprocessing
    │
    ▼
Intent Detection
    │
    ▼
Named Entity Recognition
    │
    ▼
TF-IDF Document Retrieval
    │
    ▼
Prompt Builder
    │
    ▼
Hugging Face LLM API
    │
    ▼
Generated Response
```

---

## Technologies Used

* Python 3.x
* Streamlit
* Scikit-learn
* spaCy
* Hugging Face Inference API
* NLP Techniques

  * Tokenization
  * Text Cleaning
  * TF-IDF Vectorization
  * Intent Classification
  * Named Entity Recognition (NER)

---

## Module Description

### `app.py`

Main application entry point. Runs the Streamlit-based chat interface and connects the NLP pipeline with the LLM response module.

### `nlp/preprocess.py`

Performs text cleaning, lowercasing, whitespace normalization, and special character removal.

### `nlp/tfidf.py`

Builds a TF-IDF matrix from training data chunks and retrieves the most relevant documents for a given query using cosine similarity.

### `nlp/intent.py`

Classifies user queries into one of five intents: `FEES`, `ADMISSION`, `FACULTY`, `PROGRAM`, or `GENERAL` based on keyword matching.

### `nlp/ner.py`

Extracts named entities (people, organizations, dates, etc.) from user queries using the spaCy `en_core_web_sm` model.

### `nlp/pipeline.py`

Orchestrates all NLP components — preprocessing, TF-IDF search, NER, and intent detection — into a single callable pipeline.

### `llm/prompt_builder.py`

Constructs structured prompts for the LLM using the query, detected intent, extracted entities, and retrieved context documents.

### `llm/model.py`

Handles communication with the Hugging Face Inference API, including request headers, payload configuration, and response parsing.

### `llm/generator.py`

Entry point for response generation. Combines prompt building and model inference into a single `generate_answer()` function.

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Infrix-Training-Week-3.git

cd Infrix-Training-Week-3/LLM_API
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

Activate:

**Windows**

```bash
venv\Scripts\activate
```

**Linux / MacOS**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Download spaCy Model

```bash
python -m spacy download en_core_web_sm
```

---

## Configure Hugging Face Token

Create a Hugging Face Access Token from:

https://huggingface.co/settings/tokens

Then add it to your Streamlit secrets file:

**`.streamlit/secrets.toml`**

```toml
HF_TOKEN = "your_token_here"
```

Or for quick local testing, set it directly in `app.py`:

```python
HF_TOKEN = "your_token_here"
```

---

## Running the Application

```bash
streamlit run app.py
```

The app will open in your browser automatically.

---

## Example Interaction

**User:** What are the admission requirements?

**Bot:** Based on the knowledge base, admission requires a minimum of 50% marks in intermediate or equivalent. Applicants must submit their academic transcripts, CNIC copy, and two passport-size photographs along with the admission form.

---

## Learning Objectives

This project was developed as part of the Infrix Training Program Week 3 to help trainees learn:

* NLP fundamentals and pipeline design
* Intent classification techniques
* Named Entity Recognition with spaCy
* TF-IDF based document retrieval
* Prompt engineering for LLMs
* Hugging Face Inference API integration
* Building AI-powered chat applications
* Modular Python project structure

---

## Future Improvements

* Fine-tuned custom models on domain-specific data
* Vector database integration (e.g. FAISS, Pinecone)
* Retrieval-Augmented Generation (RAG) pipeline
* Multi-turn conversation memory
* User authentication and session management
* Deployment on cloud platforms (Streamlit Cloud, HuggingFace Spaces)

---

## Author

**Abdul Hadi**

Training Program – Week 3

Building practical AI solutions with NLP and Large Language Models.
