# Conversational RAG Assistant with Memory and Tool Calling

## Project Overview

This project implements a Conversational Retrieval-Augmented Generation (RAG) Assistant capable of:

* Answering questions from a PDF document using semantic search.
* Maintaining conversation memory across multiple interactions.
* Handling follow-up questions through history-aware retrieval.
* Using external tools when the required information is not available in the document.
* Routing queries between RAG retrieval and tool execution.

The system uses Gemini as the Large Language Model (LLM), FAISS as the vector database, and Hugging Face embeddings for semantic search.

---

## Features

### 1. Conversational Memory

The assistant maintains chat history throughout the conversation.

Example:

User: What is RAG?

Assistant: RAG stands for Retrieval-Augmented Generation.

User: Explain it more.

The assistant understands that "it" refers to RAG and provides a detailed explanation.

---

### 2. History-Aware Retrieval

Follow-up questions are rewritten into standalone questions before retrieval.

Example:

Original Question:

Can you explain it more?

Rewritten Question:

Can you explain Retrieval-Augmented Generation (RAG) in more detail?

This improves retrieval accuracy and context understanding.

---

### 3. Retrieval-Augmented Generation (RAG)

The PDF document is:

1. Loaded using PyPDFLoader.
2. Split into chunks.
3. Converted into embeddings using Hugging Face embeddings.
4. Stored in a FAISS vector database.

Relevant chunks are retrieved and provided to Gemini for answer generation.

---

### 4. Tool Calling

The assistant includes an external tool:

* get_current_time()

If the answer is not available in the retrieved document context, the assistant can invoke the tool and use its output to answer the user.

---

### 5. Routing Logic

The application determines whether to:

* Answer using retrieved document context (RAG)
* Call an external tool

Flow:

User Query
↓
Question Rewriting
↓
Document Retrieval
↓
Context Evaluation
├── Relevant → RAG Answer
└── Not Relevant → Tool Call

---

## Project Structure

conversational-rag-assistant/

├── Conversational_RAG_Assistant.ipynb

├── README.md

├── requirements.txt

├── .env

├── .gitignore

└── screenshots/

```
├── retrieval_answer.png

├── followup_question.png

└── tool_call.png
```

---

## Technologies Used

* Python
* Google Gemini API
* LangChain
* FAISS
* Hugging Face Embeddings
* PyPDF
* Jupyter Notebook

---

## Installation

### Clone Repository

git clone <repository_url>

cd conversational-rag-assistant

### Create Virtual Environment

python3 -m venv cragenv

source cragenv/bin/activate

### Install Dependencies

pip install -r requirements.txt

---

## Environment Variables

Create a `.env` file in the project root:

GEMINI_API_KEY=your_gemini_api_key

---

## Run the Project

Launch Jupyter Notebook:

jupyter notebook

Open:

Conversational_RAG_Assistant.ipynb

Run all cells sequentially.

---

## Screenshots

Include screenshots demonstrating:

1. Retrieval-based answer
2. Follow-up conversational question
3. Tool calling functionality

---

## Future Improvements

* Add multiple tools
* Persist chat history using SQLite or Redis
* Add source citations
* Implement advanced tool calling using Gemini Function Calling
* Deploy as a web application using Streamlit or FastAPI

---

## Author

Sarva Vaishnavi
