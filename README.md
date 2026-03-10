# LangChain Documentation Helper (RAG)

An AI-powered assistant that answers questions about **LangChain documentation** using a **Retrieval-Augmented Generation (RAG)** pipeline.

The system crawls LangChain documentation pages, stores them as vector embeddings in a vector database, retrieves the most relevant context for a user query, and generates answers using a Large Language Model (LLM).

---

# 🚀 Features

* 🔎 **Documentation Retrieval** – Retrieves relevant LangChain documentation using vector search.
* 🤖 **AI-powered Answers** – Uses an LLM to generate answers based on retrieved documentation.
* 📚 **Source Citations** – Displays the documentation sources used to generate answers.
* 🌐 **Automated Web Crawling** – Crawls LangChain documentation pages automatically.
* ⚡ **Async Vector Indexing** – Efficiently indexes documents into the vector database.
* 💬 **Interactive Chat UI** – Streamlit interface for chatting with the documentation assistant.

---

# 🧠 Architecture

The system uses a **RAG pipeline**:

User Question
↓
Vector Search (Pinecone)
↓
Retrieve Relevant Documentation
↓
LLM (Groq)
↓
Answer with Sources

Components:

* **LLM** – Generates responses
* **Embeddings** – Converts text into vectors
* **Vector Database** – Stores and retrieves document embeddings
* **Crawler** – Extracts documentation pages
* **Agent** – Uses retrieval tools before answering

---

# 🛠 Tech Stack

| Component            | Technology                          |
| -------------------- | ----------------------------------- |
| LLM                  | Groq                                |
| Embeddings           | HuggingFace (sentence-transformers) |
| Vector Database      | Pinecone                            |
| Web Crawling         | Tavily                              |
| Framework            | LangChain                           |
| Frontend             | Streamlit                           |
| Tracing / Monitoring | LangSmith                           |

---

# 📂 Project Structure

```
RAG/
│
├── backend/
│   ├── __init__.py
│   └── core.py            # RAG pipeline logic
│
├── ingestion.py           # Documentation ingestion pipeline
├── main.py                # Streamlit application
├── logger.py              # Colored logging utilities
│
├── .env                   # API keys (not committed)
├── .gitignore
├── requirements.txt
│
└── venv/                  # Virtual environment
```

---

# ⚙️ Installation

## 1. Clone the repository

```
git clone https://github.com/yourusername/langchain-doc-helper.git
cd langchain-doc-helper
```

---

## 2. Create virtual environment

```
python -m venv venv
```

Activate it:

Windows:

```
venv\Scripts\activate
```

Mac/Linux:

```
source venv/bin/activate
```

---

## 3. Install dependencies

```
pip install -r requirements.txt
```

---

# 🔑 Environment Variables

Create a `.env` file in the root directory.

Example:

```
GROQ_API_KEY=your_groq_key
PINECONE_API_KEY=your_pinecone_key
TAVILY_API_KEY=your_tavily_key

LANGCHAIN_API_KEY=your_langsmith_key
LANGCHAIN_TRACING_V2=true
LANGCHAIN_PROJECT=Documentation Helper
```

⚠️ Never commit `.env` files.

---

# 📥 Ingest Documentation

Run the ingestion pipeline to crawl and index LangChain documentation.

```
python ingestion.py
```

The pipeline:

1. Crawls documentation pages
2. Extracts page content
3. Splits documents into chunks
4. Converts chunks into embeddings
5. Stores vectors in Pinecone

---

# 💬 Run the Application

Start the Streamlit app:

```
streamlit run main.py
```

Then open the browser and ask questions like:

* What are LangChain agents?
* What are deep agents?
* How does RAG work in LangChain?

The assistant will retrieve relevant documentation and answer with cited sources.

---

# 📊 Example Workflow

User asks a question:

```
"What are deep agents in LangChain?"
```

Pipeline:

1. Query sent to retriever
2. Pinecone searches for relevant embeddings
3. Top documents are returned
4. LLM generates answer using retrieved context
5. Sources are displayed in the UI

---

# 🧾 Logging

Custom logging utilities provide colored console output for better readability:

```
INFO
SUCCESS
WARNING
ERROR
```

These logs track:

* crawling progress
* document chunking
* vector indexing
* ingestion status

---

# 📈 Future Improvements

Possible enhancements:

* Add caching for faster responses
* Support multiple documentation sources
* Add conversation memory
* Improve UI with chat history and analytics
* Add query streaming for faster responses

---

# 🤝 Contributing

Pull requests and improvements are welcome.

Steps:

1. Fork the repository
2. Create a new branch
3. Submit a pull request

---


