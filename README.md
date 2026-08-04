# 📚 PDF RAG Assistant 

A Retrieval-Augmented Generation (RAG) application that allows users to upload one or more PDF documents and ask questions based only on the uploaded content.

The application uses Google's Gemini models for embeddings and answer generation, FAISS for vector search, LangChain for orchestration, and Streamlit for the user interface.

---

## ✨ Features

- 📄 Upload one or multiple PDF files
- ✂️ Automatic document chunking
- 🔍 Semantic search using FAISS
- 🤖 Answer generation using Google Gemini
- 📚 Displays document sources and page numbers
- 💬 Chat-based Streamlit interface
- ⚡ Fast and lightweight RAG pipeline

---

## 🛠️ Tech Stack

- Python
- Streamlit
- LangChain
- Google Gemini
- FAISS
- PyPDF
- python-dotenv

---

## 📂 Project Structure

```
📦 pdf-rag-assistant
│
├── 📂 Notebook
│   └── 📓 RAG1__Assistant.ipynb
│
├── 📂 assets
│   ├── 🖼️ architecture.png
│   ├── 🖼️ app_screenshot.png
│   
│
├── 📂 sample_data
│   ├── 📄 functions-inpython.pdf 
│   
│
│
├── 📄 .gitignore
├── 📄 README.md
├── 📄 app.py
├── 📄 embeddings.py
├── 📄 prompts.py
├── 📄 rag.py
├── 📄 requirements.txt
├── 📄 utils.py
└── 📄 vector_store.py
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/pdf-rag-assistant-gemini.git

cd pdf-rag-assistant-gemini
```

### Create Virtual Environment

```bash
python -m venv venv
```

Windows

```bash
venv\Scripts\activate
```

Linux / Mac

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 Environment Variables

Create a `.env` file in the project root.

```env
GOOGLE_API_KEY=YOUR_GEMINI_API_KEY
```

> **Note:** This project uses **Google Gemini API** only. No Groq API key is required.

---

## ▶️ Run the Application

```bash
streamlit run app.py
```

---

## 🚀 How it Works

1. Upload one or more PDF documents.
2. Extract text from PDFs.
3. Split documents into chunks.
4. Generate Gemini embeddings.
5. Store embeddings in FAISS.
6. Retrieve the most relevant chunks.
7. Gemini generates answers using only the retrieved context.
8. Display the answer with source pages.

---

## 📦 Dependencies

- streamlit
- langchain-core
- langchain-community
- langchain-text-splitters
- langchain-google-genai
- faiss-cpu
- pypdf
- python-dotenv

Install using:

```bash
pip install -r requirements.txt
```

---

## 📸 Demo output

<img width="1901" height="1003" alt="Screenshot 2026-08-04 164552" src="https://github.com/user-attachments/assets/412e0181-1127-4973-889e-857a05756b0d" />


---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Push the branch
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

---

## 👩‍💻 Author

Swati Jadhav

