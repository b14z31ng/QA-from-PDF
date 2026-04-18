# 📄 PDF Question Answering System using BERT (RAG-based)

## 🚀 Project Overview
This project implements a Retrieval-Augmented Generation (RAG) based Question Answering (QA) system that enables users to ask questions directly from the content of any PDF document. Leveraging state-of-the-art NLP models and efficient vector search, it delivers precise, context-aware answers.

## ✨ Features
- Ask questions directly from any PDF document
- Supports multiple questions in a single query (auto-splitting)
- Efficient semantic search with FAISS
- Embedding generation using SentenceTransformers
- Extractive answers via Hugging Face BERT QA model (`deepset/roberta-base-squad2`)
- Confidence scoring with normalized outputs (sigmoid on logits)
- Fail-safe mechanism for low-confidence answers
- Interactive CLI-based question answering
- Batch question support

## 🛠️ How It Works
1. **PDF Text Extraction**: Reads and extracts text from the input PDF using PyPDF.
2. **Text Chunking**: Splits the extracted text into manageable chunks for embedding.
3. **Embedding Generation**: Uses SentenceTransformers to convert text chunks into dense vector embeddings.
4. **Indexing**: Indexes embeddings with FAISS for fast similarity search.
5. **Question Processing**: Accepts single or multiple questions (auto-split if needed).
6. **Context Retrieval**: Retrieves the most relevant text chunks for each question using FAISS.
7. **Answer Extraction**: Applies the BERT QA model to extract answers from the retrieved context.
8. **Confidence Scoring**: Normalizes model logits with sigmoid to provide confidence scores.
9. **Fail-safe**: Returns a fallback message for low-confidence answers.

## 📦 Installation Instructions
```bash
pip install sentence-transformers
pip install faiss-cpu
pip install transformers
pip install pypdf
```

## ▶️ Usage Instructions
- **Notebook**: Open and run the `QA_from_PDF.ipynb` notebook step by step.
- **Script (if available)**: Run the script with your PDF and questions:
  ```bash
  python qa_from_pdf.py --pdf yourfile.pdf --questions "What is...?"
  ```
- **CLI**: Follow the prompts to enter your PDF path and questions interactively.

## 📝 Example Output
```
Q: What is the main topic of the document?
A: The document discusses the implementation of a RAG-based QA system for PDFs.
Confidence: 0.92

Q: Who developed the system?
A: The system was developed by the project team.
Confidence: 0.87
```

## 📁 Project Structure
- `QA_from_PDF.ipynb` — Main Jupyter notebook for interactive QA
- `qa_from_pdf.py` — (Optional) Script version for CLI usage
- `README.md` — Project documentation

## 🔮 Future Improvements
- Add reranking of retrieved contexts for improved answer accuracy
- Develop a web-based or GUI interface
- Support for more file formats (e.g., DOCX, TXT)
- Dataset generation for fine-tuning
- Integration with cloud storage for large PDFs

## 📄 License
This project is licensed under the MIT License.
