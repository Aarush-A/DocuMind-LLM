# DocuMind LLM - Agentic RAG

A powerful, specialized document retrieval-augmented generation (RAG) system running purely on your local machine. This application is designed to ingest PDFs, embed them using BAAI/bge-small-en-v1.5, store them in ChromaDB, and leverage the **Groq LLaMA 3.1 8B** model to intelligently answer complex questions.

It specifically features an internal "Reasoning Pipeline" where it dynamically translates the English chunks into Chinese for the LLM to process context more efficiently, before responding to the user in fluent English.

---

## 🚀 Features

- **Blazing Fast Backend:** Powered by FastAPI for robust API routing and static file serving.
- **Premium User Interface:** A sleek, glassmorphic dark-themed UI built with Pure HTML/CSS for a native app feel. No heavy frontend frameworks.
- **Agentic Pipeline:** Extracts, chunks, vectorizes via HuggingFace locally, and reasons using Groq Cloud.
- **Context Inspector:** Users can toggle to see exactly which documents and what translated (ZH) / native (EN) context the LLM used to derive its answer.
- **Local Embedded Storage:** Persists vector embeddings onto disk using ChromaDB (no third-party cloud vector stores required).

## 🗂️ Project Architecture

```
llmrag/
│
├── backend/
│   ├── main.py           # FastAPI entry point, handles Routing & Static Mount
│   └── rag_engine.py     # LlamaIndex & ChromaDB interaction, querying logic
│
├── frontend/             # Sent as static files via FastAPI
│   ├── index.html        # App layout and Sidebar
│   ├── style.css         # UI Design System (colors, animations, typography)
│   └── app.js            # Interacts with API endpoints (/upload, /query, /documents)
│
├── data/                 # Local directory where PDF uploads are saved
├── chroma_db/            # Local SQLite/Parquet DB for Chroma Vectors
├── requirements.txt      # Python Dependencies
└── .env                  # Environment file (GROQ_API_KEY)
```

## 🛠️ Installation & Setup

### Prerequisites
Make sure you have **Python 3.10+** installed.

1. **Clone or Open the Repository**
   Navigate to the target directory:
   ```cmd
   cd C:\Users\dell\Desktop\llmrag
   ```

2. **Set up a Virtual Environment (Recommended)**
   ```cmd
   python -m venv .venv
   .venv\Scripts\activate
   ```

3. **Install Dependencies**
   ```cmd
   pip install -r requirements.txt
   ```

4. **Add Your Keys**
   Ensure an `.env` file exists in the root of the project with your Groq credentials:
   ```env
   GROQ_API_KEY=your-api-key-here
   ```

## 🏃‍♂️ Running the Server

Start the FastAPI application. By default, it runs on port `8000`.

```cmd
uvicorn backend.main:app --reload
```

Once running, simply open your browser and navigate to:
[http://127.0.0.1:8000](http://127.0.0.1:8000)

## 📖 Usage

1. **Upload Documents:** Use the drag & drop zone in the left sidebar to upload PDF files. You will see a loader indicating the chunk processing progress.
2. **Review Context:** The uploaded PDFs will be visible in the sidebar. You can also delete documents if you wish to clear your vector store.
3. **Chat:** Ping the AI via the text box at the bottom. 
4. **Inspect Steps:** Once the model responds, click the `View EN/ZH Contexts` button below its response to verify the chunk alignments!

## 🔧 Troubleshooting

- **No module named 'fastapi'**: Ensure your virtual environment is activated and `pip install -r requirements.txt` executed successfully.
- **Missing context / Empty response**: The embedding might not have had sufficient overlapping context to answer the question, or there weren't matches. Lowering the similarity threshold or asking a more specific question helps.

---
*Built with ❤️ utilizing LlamaIndex, ChromaDB, and Groq.*
