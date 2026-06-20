# 📄 PDF RAG Chat Application

A Retrieval-Augmented Generation (RAG) application that allows users to upload PDF documents and ask natural language questions about their content. The system retrieves relevant document sections using vector search and generates context-aware responses using a Large Language Model (LLM).

---

## 🚀 Features

### 📂 PDF Upload & Processing

* Upload single or multiple PDF documents.
* Drag-and-drop and file explorer support.
* File type and size validation.
* Secure temporary storage before processing.

### ✂️ Intelligent Document Chunking

* Extract text from uploaded PDFs.
* Split documents into semantic chunks using Recursive Character Text Splitter.
* Configurable chunk size and overlap.
* Preserves context across chunk boundaries.

### 🧠 Embedding Generation

* Convert text chunks into vector embeddings.
* Supports:

  * Ollama Embedding Models (Local)
  * OpenAI Embedding Models (Cloud)

### 🗄️ Vector Database

* Store embeddings in a vector database.
* Fast similarity search for document retrieval.
* Supports:

  * ChromaDB
  * FAISS
  * Pinecone (Optional)

### 🔍 Retrieval-Augmented Generation (RAG)

* Convert user queries into embeddings.
* Retrieve top-k relevant document chunks.
* Inject retrieved context into prompts.
* Reduce hallucinations using grounded context.

### 💬 Conversational Chat Interface

* Multi-turn conversation support.
* Session memory management.
* Real-time streaming responses using SSE/WebSockets.

### 🛡️ Security

* MIME type validation.
* File size restrictions.
* Input sanitization.
* Secure document handling.

---

## 🏗️ System Architecture

User Upload PDF
↓
PDF Processing
↓
Text Extraction
↓
Chunking
↓
Embedding Generation
↓
Vector Database
↓
User Question
↓
Query Embedding
↓
Similarity Search
↓
Retrieve Top-K Chunks
↓
LLM Prompt Construction
↓
Answer Generation
↓
Streaming Response

---

## 🛠️ Tech Stack

### Frontend

* React.js
* Tailwind CSS
* Axios
* Socket.IO / SSE

### Backend

* Node.js
* Express.js

### AI & RAG

* LangChain
* Ollama
* OpenAI API

### Vector Database

* ChromaDB
* FAISS

### PDF Processing

* pdf-parse

### Deployment

* Docker
* Kubernetes

---

## 📁 Project Structure

```
pdf-rag-chat/
│
├── client/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── server/
│   ├── controllers/
│   ├── routes/
│   ├── services/
│   ├── middleware/
│   ├── uploads/
│   └── package.json
│
├── vectorstore/
│
├── docs/
│
├── docker/
│
├── kubernetes/
│
├── .env
├── docker-compose.yml
└── README.md
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/your-username/pdf-rag-chat.git

cd pdf-rag-chat
```

### Install Dependencies

#### Backend

```bash
cd server
npm install
```

#### Frontend

```bash
cd ../client
npm install
```

---

## 🔑 Environment Variables

Create a `.env` file in the server directory.

### Using OpenAI

```env
OPENAI_API_KEY=your_api_key

PORT=5000

CHUNK_SIZE=512
CHUNK_OVERLAP=64

VECTOR_DB=chroma
```

### Using Ollama

```env
OLLAMA_BASE_URL=http://localhost:11434

EMBEDDING_MODEL=nomic-embed-text

LLM_MODEL=llama3

PORT=5000
```

---

## 🦙 Install Ollama

Download and install Ollama:

```bash
https://ollama.com/download
```

Pull required models:

```bash
ollama pull llama3

ollama pull nomic-embed-text
```

Verify:

```bash
ollama list
```

---

## ▶️ Running the Application

### Start Backend

```bash
cd server

npm run dev
```

Backend runs on:

```bash
http://localhost:5000
```

### Start Frontend

```bash
cd client

npm start
```

Frontend runs on:

```bash
http://localhost:3000
```

---

## 🐳 Running with Docker

Build images:

```bash
docker-compose build
```

Start containers:

```bash
docker-compose up
```

Run in detached mode:

```bash
docker-compose up -d
```

Stop containers:

```bash
docker-compose down
```

---

## ☸️ Kubernetes Deployment

Apply manifests:

```bash
kubectl apply -f kubernetes/
```

Check pods:

```bash
kubectl get pods
```

Check services:

```bash
kubectl get svc
```

---

## 🔄 Application Workflow

1. Upload PDF document.
2. Extract text from PDF.
3. Split text into chunks.
4. Generate embeddings.
5. Store vectors in vector database.
6. User asks a question.
7. Generate query embedding.
8. Retrieve top-k relevant chunks.
9. Construct context-aware prompt.
10. LLM generates response.
11. Stream response to frontend.

---

## 📈 Future Improvements

* Multi-document search
* User authentication
* Persistent chat history
* Citation support
* OCR for scanned PDFs
* Hybrid search (BM25 + Vector Search)
* Multi-modal RAG
* Document summarization

---

## 🤝 Contributing

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push to your branch.
5. Create a Pull Request.

---

## 📜 License

This project is licensed under the MIT License.
