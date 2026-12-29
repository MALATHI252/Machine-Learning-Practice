# Company HR Document – RAG Project

## Project Description
This project explores the fundamentals of Retrieval-Augmented Generation (RAG) using a company HR document as the knowledge source.

The document (`companyhrdoc.txt`) contains HR-related information that can be used to answer questions based on its content.

## Objective
- Understand the basic RAG workflow.
- Load and read documents using Python.
- Prepare company documents for processing.
- Build a question-answering system using document content.

## Project Structure

```text
RAG/
├── companyhrdoc.txt
├── rag.ipynb
└── README.md
```

## Technologies Used
- Python
- Google Colab
- Google Drive
- Large Language Models (LLMs)

## Current Implementation
The project loads a text document from Google Drive using Python's file-handling functionality.

```python
with open("/content/drive/MyDrive/RAG/companyhrdoc.txt", "r") as file:
    document = file.read()

print(document)
```

## Learning Outcomes
- Reading text files using Python.
- Understanding document-based question answering.
- Exploring the fundamentals of Retrieval-Augmented Generation.

## Future Improvements
- Implement document chunking.
- Generate text embeddings.
- Store embeddings in a vector database.
- Retrieve relevant document chunks.
- Integrate an LLM to generate answers from retrieved content.
