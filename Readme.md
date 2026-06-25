# ⚖️ LegalLens – RAG-Powered Legal Assistant

LegalLens is an advanced **Retrieval-Augmented Generation (RAG)** application designed to deliver **accurate, book-verified legal information**.  
Unlike standard AI chatbots that may hallucinate, LegalLens retrieves content from **trusted legal books, acts, research papers, and case law documents**, ensuring factual and reliable responses.

Built using **Gemini**, **Pinecone**, **MongoDB**, and **FastAPI**, LegalLens is ideal for **law students, advocates, researchers**, and anyone seeking trustworthy legal knowledge.

---

## 🚀 Features

- 🔍 **Law-Aware Semantic Search**  
  Search legal topics such as IPC, CrPC, Constitutional Law, Contracts, and more.

- 📘 **Verified Legal Sources**  
  Responses are retrieved directly from real legal books and documents.

- 🧠 **RAG Pipeline Integration**  
  Uses Pinecone vector search + Gemini LLM to generate context-aware answers.

- 💬 **Chat Interface**  
  Interactive chat system for smooth legal query handling.

- 🏷️ **Metadata Included**  
  Each search result contains:
  - Book Title  
  - Section/Page Reference  
  - Chapter Name  
  - Confidence Score  

- 🗂️ **Easy Knowledge Base Expansion**  
  Add new legal documents without retraining the model.

---

## 🧩 Project Architecture

PDF → Chunking → Embedding → Pinecone → Query → Context → Gemini → Final Answer

---

A full pipeline from legal document ingestion → embedding → vector retrieval → LLM-based answer generation.

---

## 🛠️ Tech Stack

| Layer            | Technology                        |
|------------------|------------------------------------|
| Embedding Model  | `all-mpnet-base-v2`                |
| Vector Store     | Pinecone                           |
| LLM              | Gemini (Google AI)                 |
| Database         | MongoDB                            |
| Backend          | FastAPI / Flask                    |
| PDF Parsing      | PyMuPDF, Custom Splitters          |
| Vector Pipeline  | RAG (Retrieval + Generation)       |
| Frontend (UI)    | React / Streamlit / Flutter        |

---

## ⚙️ How LegalLens Works

1. **Document Ingestion**  
   Legal PDFs (Acts, IPC, case laws, books) are extracted using PyMuPDF.

2. **Text Chunking**  
   Content is split using Recursive Text Splitter for high-quality semantic retrieval.

3. **Embedding Generation**  
   Text is embedded using `all-mpnet-base-v2`.

4. **Vector Storage**  
   Chunks + metadata are stored in Pinecone.

5. **Query Processing**  
   User query → converted to vector → relevant chunks retrieved.

6. **LLM-Based Answering**  
   Gemini uses the retrieved legal context to generate accurate, citation-backed responses.

---

## 📌 Use Cases

- ⚖️ Law students preparing for exams  
- 👩‍⚖️ Lawyers verifying legal references  
- 📚 Researchers accessing legal data  
- 👨‍🏫 Professors preparing notes or teaching material  
- 🧾 Anyone needing accurate legal insights  

---

## 🧱 Future Improvements

- 🎤 Voice input + text-to-speech  
- 📱 Mobile app version  
- 📝 Automated case law summarization  
- 📚 Expand dataset with judgements & amendments  
- 🧬 Fine-tuned legal QA model  

---

## 💻 Installation & Running Locally

```bash
git clone https://github.com/shrajal23022005/Legal_Lens
cd legal_lens
pip install -r requirements.txt
python app/main.py

---
👨‍💻 Author

Shrajal Mishra
GitHub: https://github.com/shrajal23022005

LinkedIn: https://www.linkedin.com/in/shrajal-mishra-41204a231/

