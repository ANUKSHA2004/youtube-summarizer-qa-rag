# AI-Powered YouTube Summarizer & QA Tool with RAG

## 📌 Project Overview

This project demonstrates an AI-powered YouTube Video Summarization and Question-Answering (QA) tool built using Retrieval-Augmented Generation (RAG).

The application extracts information from YouTube video transcripts, processes the textual content, generates embeddings, and retrieves relevant information to answer user questions.

Using LangChain, FAISS, a Large Language Model (LLM), and Streamlit, the tool provides an interactive interface for summarizing video content and answering questions based on the transcript.

## 🎯 Objectives

- Extract transcripts from YouTube videos.
- Summarize video content using Large Language Models.
- Build a question-answering system using RAG.
- Generate embeddings from transcript text.
- Store and retrieve relevant information using FAISS.
- Develop an interactive application using Streamlit.

## 🛠️ Technologies Used

- Python
- LangChain
- FAISS
- Streamlit
- Large Language Models (LLMs)
- Retrieval-Augmented Generation (RAG)
- Vector Embeddings
- YouTube Transcript Loader
- Natural Language Processing (NLP)

## ⚙️ Project Workflow

1. Input a YouTube video URL.
2. Extract the video transcript.
3. Split the transcript into manageable text chunks.
4. Generate vector embeddings.
5. Store embeddings in a FAISS vector database.
6. Retrieve relevant transcript chunks based on user queries.
7. Generate answers using an LLM.
8. Display summaries and answers through Streamlit.

## 🧠 Key Concepts

### Retrieval-Augmented Generation (RAG)
RAG combines information retrieval with generative AI to produce answers grounded in retrieved contextual information.

### LangChain
A framework for building applications powered by Large Language Models.

### FAISS
A vector similarity search library used to efficiently retrieve relevant transcript chunks.

### Large Language Models (LLMs)
Models capable of understanding and generating natural language responses.

### Streamlit
A Python framework used to create interactive web applications.

## 📂 Repository Structure

```text
youtube-summarizer-qa-rag/
│
├── README.md
├── requirements.txt
├── screenshots/
│   ├── app-home.png
│   ├── video-summary.png
│   └── qa-results.png
├── LICENSE
└── .gitignore
```

## 🚀 How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/youtube-summarizer-qa-rag.git
```

### 2. Navigate to the Project Directory

```bash
cd youtube-summarizer-qa-rag
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch the Application

```bash
streamlit run app.py
```

Note: The application entry point and dependencies may vary depending on the lab implementation.

## 📸 Screenshots

Screenshots of the application interface and output will be added here.

### Application Interface

![Application Interface](screenshots/app-home.png)

### Video Summary

![Video Summary](screenshots/video-summary.png)

### Question Answering

![Question Answering](screenshots/qa-results.png)

## 📚 Learning Outcomes

- Understanding Retrieval-Augmented Generation (RAG).
- Building transcript-based question-answering systems.
- Using LangChain for LLM application development.
- Implementing vector retrieval with FAISS.
- Developing interactive AI applications using Streamlit.
- Understanding the fundamentals of AI-powered video summarization.

## 🎓 Course

IBM Skills Network Labs (SN Labs)

Lab: AI-Powered YouTube Summarizer, QA Tool with RAG, LangChain, FAISS

## 👩‍💻 Author

Anuksha K

M.Tech Data Science

## 📄 Disclaimer

This repository is intended for educational purposes as part of hands-on learning in Generative AI, RAG, and LangChain.
