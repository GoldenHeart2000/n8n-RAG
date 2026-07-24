# 🤖 RAG Chatbot using n8n, OpenAI & Pinecone

A **Retrieval-Augmented Generation (RAG)** chatbot built with **n8n**, **OpenAI GPT**, **OpenAI Embeddings**, and **Pinecone Vector Database**. The workflow allows users to ask questions about uploaded documents while ensuring answers are generated **only from the retrieved document context**, minimizing hallucinations.

---

# 🚀 Features

- 📄 Upload and index PDF documents
- ✂️ Automatic document chunking
- 🧠 Generate vector embeddings using OpenAI
- 📚 Store embeddings in Pinecone Vector Database
- 🔍 Semantic similarity search
- 🤖 AI Agent powered by OpenAI GPT
- 💬 Context-aware document question answering
- ⚡ Built entirely using n8n workflows
- 🔒 Hallucination prevention using strict system prompts

---

# 🛠️ Tech Stack

- n8n
- OpenAI GPT
- OpenAI Embeddings
- Pinecone
- Google Drive
- Vector Databases
- Generative AI
- Retrieval-Augmented Generation (RAG)

---

# 📂 Project Structure

```
RAG-Chatbot/
│
├── Vector_Embedding.json      # Document indexing workflow
├── RAG.json                   # Chatbot workflow
├── README.md
```

---

# 📖 Workflow Overview

The project consists of **two independent n8n workflows**.

## 1️⃣ Vector Embedding Workflow

This workflow prepares documents for retrieval.

### Steps

1. Manual Trigger
2. Download PDF from Google Drive
3. Load document
4. Split document into chunks
5. Generate embeddings using OpenAI
6. Store vectors in Pinecone

### Workflow

```
Manual Trigger
      │
      ▼
Google Drive
      │
      ▼
Document Loader
      │
      ▼
Recursive Character Text Splitter
      │
      ▼
OpenAI Embeddings
      │
      ▼
Pinecone Vector Store
```

---

## 2️⃣ RAG Chatbot Workflow

This workflow answers user questions.

### Steps

1. Receive user query
2. Generate query embedding
3. Retrieve relevant document chunks from Pinecone
4. Send retrieved context to GPT
5. Return grounded response

### Workflow

```
Chat Trigger
      │
      ▼
AI Agent
      │
      ├──────────────► OpenAI GPT
      │
      └──────────────► Pinecone
                           ▲
                           │
                  OpenAI Embeddings
```

---

# 🧠 System Prompt

The AI Agent is instructed to:

- Answer **only** from retrieved document context
- Never hallucinate
- Never use external knowledge
- Reply

```
"I don't know based on the provided data."
```

when the answer is unavailable.

This ensures reliable and grounded responses.

---

# 📦 Prerequisites

- n8n
- OpenAI API Key
- Pinecone Account
- Google Drive Account
- PDF documents

---

# ⚙️ Setup

## Step 1

Clone the repository

```bash
git clone https://github.com/yourusername/rag-chatbot-n8n.git
```

---

## Step 2

Open n8n

```
http://localhost:5678
```

---

## Step 3

Import

```
Vector_Embedding.json
```

and

```
RAG.json
```

into n8n.

---

## Step 4

Configure credentials

### OpenAI

- API Key

---

### Pinecone

- API Key
- Environment
- Index Name

---

### Google Drive

Authenticate your Google Drive account.

---

# ▶️ Running the Project

## First

Run

```
Vector_Embedding.json
```

This will

- Download PDF
- Chunk document
- Generate embeddings
- Store vectors in Pinecone

---

## Then

Activate

```
RAG.json
```

Open the Chat Trigger URL and ask questions about the uploaded document.

---

# 💡 Example Questions

- What is the leave policy?
- How many PTO days are allowed?
- Explain the reimbursement policy.
- What are the working hours?
- Is work from home allowed?

---

# 📊 Architecture

```
                PDF
                 │
                 ▼
          Google Drive
                 │
                 ▼
        Document Loader
                 │
                 ▼
        Text Splitter
                 │
                 ▼
      OpenAI Embeddings
                 │
                 ▼
     Pinecone Vector DB
                 ▲
                 │
         User Question
                 │
                 ▼
           Chat Trigger
                 │
                 ▼
            AI Agent
                 │
        Retrieves Context
                 │
                 ▼
          OpenAI GPT
                 │
                 ▼
            Final Answer
```

---

# 📚 Concepts Covered

- Retrieval-Augmented Generation (RAG)
- Large Language Models (LLMs)
- Prompt Engineering
- AI Agents
- OpenAI API
- OpenAI Embeddings
- Semantic Search
- Vector Databases
- Pinecone
- Document Chunking
- Recursive Character Text Splitting
- Knowledge Base Chatbots
- Context Injection
- Workflow Automation
- No-Code AI
- API Integration

---

# 📷 Screenshots

Add screenshots of:

- Vector Embedding Workflow
- RAG Workflow
- Pinecone Dashboard
- Chat Interface
- Sample Responses

Example

```
screenshots/
    vector_embedding.png
    rag_workflow.png
    pinecone_dashboard.png
    chatbot.png
```

---

# 🎯 Learning Outcomes

After completing this project, you will understand:

- How RAG works
- Building AI agents using n8n
- Vector embeddings
- Pinecone integration
- Semantic search
- OpenAI GPT integration
- Prompt engineering
- Hallucination prevention
- Knowledge base chatbot development

---

# 🔮 Future Improvements

- Multi-document support
- PDF upload through UI
- Conversation memory
- Metadata filtering
- Hybrid Search
- Azure OpenAI support
- Local LLM support (Ollama)
- FAISS support
- ChromaDB support
- Source citation in responses
- Web deployment

---

# 👨‍💻 Author

**Sarthak Mukherjee**

- LinkedIn: https://linkedin.com/in/sarthak-mukherjee-66271220a
- GitHub: https://github.com/GoldenHeart2000

---

# ⭐ If you found this project useful

- ⭐ Star the repository
- 🍴 Fork the project
- 🤝 Contribute
- 📢 Share it with others

---

# 📄 License

This project is intended for educational and learning purposes.
Feel free to use, modify, and improve it.
