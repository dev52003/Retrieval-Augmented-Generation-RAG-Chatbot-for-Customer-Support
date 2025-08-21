# RAG-based Customer Support Chatbot

A sophisticated conversational AI agent designed to provide customer support for an online auto parts store using a Retrieval-Augmented Generation (RAG) pipeline.

## Overview

This project implements a complete RAG system from scratch without relying on frameworks like LangChain. It uses a local knowledge base, converts it into vector embeddings for efficient semantic search, and integrates a powerful Large Language Model (LLM) to generate accurate, context-aware answers. The chatbot is designed to be a helpful customer support agent, answering questions based only on the information it has been provided.

## Features

-   **Context-Aware Responses:** Answers user questions by retrieving relevant information from a predefined knowledge base.
-   **Semantic Search:** Uses vector embeddings (`fastembed`) and a vector database (`sqlite-vec`) to understand the meaning behind a user's query, not just keywords.
-   **High-Performance LLM:** Integrates the Llama 3 (70B) model via the high-speed Groq API for real-time, natural language generation.
-   **Conversational Memory:** Maintains the context of the conversation to answer follow-up questions coherently.
-   **Built from Scratch:** Demonstrates a fundamental understanding of RAG pipelines by using specialized libraries for each component.
-   **Graceful Fallbacks:** Politely informs the user when a question cannot be answered from the knowledge base.

## How It Works

The application follows a classic Retrieval-Augmented Generation workflow:

1.  **Data Ingestion:** A knowledge base of Frequently Asked Questions (FAQs) is loaded into a standard SQLite database.
2.  **Embedding:** The text from the knowledge base is converted into numerical vector embeddings using the `fastembed` library.
3.  **Indexing:** These embeddings are stored and indexed in a `sqlite-vec` virtual table, creating a searchable vector database.
4.  **Retrieval:** When a user asks a question, the query is embedded, and a semantic search is performed on the vector database to find the most relevant pieces of information (context).
5.  **Augmentation:** The retrieved context is combined with the original user query into a carefully crafted prompt.
6.  **Generation:** This augmented prompt is sent to the Llama 3 LLM via the Groq API, which generates a final, accurate, and human-like response.

## Technology Stack

-   **LLM:** Llama 3 70B (`llama3-70b-8192`)
-   **LLM Hosting:** Groq API
-   **Vector Embeddings:** `fastembed`
-   **Vector Database:** `sqlite-vec`
-   **Database:** SQLite
-   **Core Language:** Python

## Setup and Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/dev52003/Retrieval-Augmented-Generation-RAG-Chatbot-for-Customer-Support.git
    cd Retrieval-Augmented-Generation-RAG-Chatbot-for-Customer-Support
    ```

2.  **Create a virtual environment (recommended):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    ```

3.  **Install the required packages:**
    Create a `requirements.txt` file with the following content:
    ```
    fastembed==0.3.4
    sqlite-vec==0.1.1
    groq==0.9.0
    httpx==0.27.2
    ipython-sql
    ```
    Then, install the packages:
    ```bash
    pip install -r requirements.txt
    ```

## Configuration

Before running the application, you need to set up your Groq API key.

-   Get your API key from the [Groq Console](https://console.groq.com/keys).
-   Set it as an environment variable in your terminal:
    ```bash
    export GROQ_API_KEY="your_api_key_here"
    ```
    Alternatively, you can replace the placeholder in the code directly, but using environment variables is recommended.

## Usage

The project is structured as a Jupyter Notebook (`RAG_Application.ipynb`). To run it:

1.  Start the Jupyter Notebook server:
    ```bash
    jupyter notebook
    ```
2.  Open the `RAG_Application.ipynb` file.
3.  Run the cells sequentially from top to bottom. The initial cells will build the database and the vector index.
4.  The final cells demonstrate how to ask questions and receive answers from the chatbot. You can modify the `query` variable in these cells to ask your own questions.