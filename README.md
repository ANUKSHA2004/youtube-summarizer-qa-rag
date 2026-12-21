# AI-Powered YouTube Summarizer & QA Tool with RAG

## 📌 Project Overview

This project demonstrates an AI-powered YouTube Video Summarization and Question-Answering (QA) application using Retrieval-Augmented Generation (RAG).

The application extracts transcripts from YouTube videos, processes the text, generates vector embeddings, and retrieves relevant information to answer user queries.

By integrating LangChain, FAISS, Large Language Models (LLMs), and Gradio, the application enables users to summarize YouTube videos and interact with video content through natural language questions.

## 🎯 Objectives

- Extract transcripts from YouTube videos.
- Generate concise summaries of video content.
- Build a question-answering system using RAG.
- Convert transcript chunks into vector embeddings.
- Store and retrieve relevant information using FAISS.
- Develop an interactive user interface using Gradio.

## 🛠️ Technologies Used

- Python
- LangChain
- FAISS
- Gradio
- Large Language Models (LLMs)
- Retrieval-Augmented Generation (RAG)
- Vector Embeddings
- YouTube Transcript API
- Natural Language Processing (NLP)

## ⚙️ Project Workflow

1. **YouTube URL Input:** Provide the URL of the YouTube video.
2. **Transcript Extraction:** Extract the video's transcript.
3. **Text Splitting:** Divide the transcript into smaller, manageable chunks.
4. **Embedding Generation:** Convert text chunks into numerical vector representations.
5. **Vector Storage:** Store embeddings using the FAISS vector database.
6. **Information Retrieval:** Retrieve relevant transcript chunks based on user questions.
7. **Answer Generation:** Use an LLM to generate context-aware answers.
8. **User Interface:** Display summaries and question-answering results using Gradio.

## 🧠 Key Concepts

### 1. Retrieval-Augmented Generation (RAG)

RAG combines information retrieval with generative AI. It retrieves relevant contextual information before generating responses using an LLM.

### 2. LangChain

A framework for developing applications powered by Large Language Models.

### 3. FAISS

A vector similarity search library used to efficiently retrieve relevant information from high-dimensional embeddings.

### 4. Large Language Models (LLMs)

AI models capable of understanding and generating human-like natural language responses.

### 5. Gradio

A Python framework used to create interactive interfaces for machine learning and AI applications.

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

### 4. Configure API Credentials

Configure the required LLM API credentials using environment variables.

Do not upload API keys or secrets to GitHub.

### 5. Run the Application

```bash
python app.py
```

The application entry point may vary depending on the original lab implementation.

## 📚 Learning Outcomes

- Understanding Retrieval-Augmented Generation (RAG).
- Extracting and processing YouTube video transcripts.
- Building transcript-based question-answering systems.
- Working with LangChain and LLM integrations.
- Implementing vector similarity search using FAISS.
- Developing interactive AI applications using Gradio.


## 👩‍💻 Author

**Anuksha K**

M.Tech Data Science

## 📄 Disclaimer

This project is developed for educational purposes as part of hands-on learning in Generative AI, LangChain, and Retrieval-Augmented Generation.
