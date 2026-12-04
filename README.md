# Document-Based Retrieval-Augmented Generation (RAG) System

## Project Overview

This project implements a Retrieval-Augmented Generation (RAG) system using Python, Google's Gemini API, and ChromaDB.

The system retrieves relevant information from a PDF document and provides it as context to a Large Language Model (LLM) to generate answers grounded in the document.

The project also compares the responses generated with and without RAG to demonstrate the importance of document retrieval.

## Technologies Used

- Python
- Google Gemini API
- Gemini Embedding Model (`gemini-embedding-001`)
- ChromaDB
- PyPDF
- tiktoken
- Google Colab

## Dataset

The project uses a custom 16-page educational PDF document titled **Python for Beginners**.

The document is used as the knowledge source for extracting information and answering document-specific questions.

## Project Workflow

1. **PDF Text Extraction:** Extract text from all 16 pages using PyPDF.
2. **Text Chunking:** Divide the extracted text into smaller chunks using a tokenizer.
3. **Chunk Overlap:** Use 500 tokens per chunk with 80 tokens of overlap to preserve contextual information.
4. **Embedding Generation:** Generate vector embeddings for document chunks using Google's Gemini embedding model.
5. **Vector Database:** Store the embeddings, text chunks, and page metadata in ChromaDB.
6. **Information Retrieval:** Convert user questions into embeddings and retrieve the three most relevant chunks using similarity search.
7. **Answer Generation:** Pass the retrieved document context to Gemini to generate answers grounded in the source document.
8. **Performance Comparison:** Compare the responses generated with and without RAG.

## RAG vs. Without RAG Comparison

A document-specific question was used to evaluate the system:

**Question:** According to the Python for Beginners handout, what is Mira's sample learner code?

### Without RAG

The model could not identify the answer because the document context was not provided.

### With RAG

The model successfully retrieved the relevant information and generated the answer:

**Answer:** Mira's sample learner code is `PY-204`.

**Source:** PDF page 16.

**Retrieved source pages:** 16, 1, 14.

This comparison demonstrates how RAG enables a language model to use relevant external document information when answering specific questions.

## Project Structure

```text
document-based-rag-system/
├── RAG_Project_Colab.ipynb
├── README.md
├── requirements.txt
└── documents/
    └── python_for_beginners_16_pages.pdf
```

## Installation and Execution

### 1. Clone the repository

Replace `YOUR_USERNAME` with your GitHub username.

```bash
git clone https://github.com/YOUR_USERNAME/document-based-rag-system.git
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Open the notebook

Open `RAG_Project_Colab.ipynb` using Google Colab.

### 4. Configure the API key

Generate a Gemini API key through Google AI Studio and enter it when prompted by the notebook.

The API key is entered using Python's `getpass()` function. Never upload your API key to GitHub.

### 5. Provide the dataset

Make sure `python_for_beginners_16_pages.pdf` is available at the file path expected by the notebook. If running in Google Colab, upload the PDF when prompted or place it in the expected location.

### 6. Run the notebook

Execute the notebook cells in order to extract text, create chunks, generate embeddings, store vectors, retrieve relevant information, and generate answers.

## Requirements

- Python 3
- Google Gemini API key
- Internet connection for Gemini API access
- Google Colab or a compatible Python environment

## Notes

- The notebook uses ChromaDB's in-memory client. Its collection is recreated when the runtime is restarted and the notebook is run again.
- The Gemini API key is required for embedding generation and answer generation. Keep it private and do not commit it to the repository.

## Conclusion

This project demonstrates the implementation of a document-based Retrieval-Augmented Generation system.

By combining document processing, vector embeddings, similarity-based retrieval, and Gemini language generation, the system can answer questions using information from an external PDF document.

The comparison between RAG and non-RAG responses demonstrates the value of retrieving relevant context for document-specific question answering.

## Author

**Asna Abbas**

MSc Data Analytics and Computational Science
