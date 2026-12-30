# 🚀 [Tips Hindawi](https://www.tipshindawi.com/) Challenge (June–July) 2026

> 🏆 This repository is my official submission for the [**Tips Hindawi**](https://www.tipshindawi.com/) **Challenge (June–July) 2026**.

## 👤 Participant

| Field            | Value                                |
| ---------------- | ------------------------------------ |
| Full Name        | Momen Yousri                         |
| Project Name     | Food Rescue AI                       |
| GitHub Username  | MomenYousri                          |
| Challenge Batch  | June–July 2026                       |
| Training Program | Large Language Models (LLMs) Program |
| Organization     | [**Edrak for Ai**](https://edrak4ai.com/en) |

---

# 📖 Project Overview

**Food Rescue AI** is an AI-powered food donation and rescue platform designed to reduce food waste by connecting food donors with charitable organizations in Beheira, Egypt.

The project integrates a food donation management system with a Large Language Model (LLM) and Retrieval-Augmented Generation (RAG) pipeline to provide intelligent, context-aware assistance using a specialized knowledge base.

The RAG system processes PDF, TXT, and Markdown documents, cleans and splits the extracted text into chunks, generates multilingual embeddings, and stores them in a FAISS vector database. When a user asks a question, the system retrieves relevant information and passes it to the Qwen language model to generate a context-grounded response.

The project also includes a structured directory of charitable organizations in Beheira to support future food donation coordination.

---

# ✨ Features

* **Food Donation Management:** Register and manage food donations, including donor information, food type, quantity, estimated portions, pickup location, and deadlines.
* **Beheira Charity Directory:** Organize publicly available information about charitable organizations in Beheira Governorate.
* **Document Processing:** Extract and process information from PDF, TXT, and Markdown documents.
* **Text Chunking:** Split documents into smaller overlapping chunks to improve information retrieval.
* **Multilingual Embeddings:** Generate semantic embeddings using the multilingual E5 model.
* **FAISS Vector Search:** Store embeddings and retrieve relevant document chunks through similarity search.
* **LLM Integration:** Use Qwen 2.5 1.5B Instruct to generate context-aware answers.
* **Retrieval-Augmented Generation:** Combine semantic retrieval with LLM-based response generation.
* **Model Evaluation:** Include retrieval evaluation using Recall@5 and Mean Reciprocal Rank (MRR@5).
* **Optional Fine-Tuning:** Prepare a QLoRA/LoRA workflow using PEFT and TRL for future model customization.

---

# 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Deep Learning | PyTorch |
| LLM | Qwen 2.5 1.5B Instruct |
| NLP & Embeddings | Sentence Transformers, Multilingual E5 |
| Vector Database | FAISS |
| Model Framework | Hugging Face Transformers |
| Document Processing | PyPDF |
| Fine-Tuning | PEFT, TRL, LoRA, QLoRA |
| Web Application | Streamlit |
| Database | SQLite |
| Development Environment | Kaggle Notebook, VS Code |
| Deployment Testing | Cloudflare Tunnel |

---

# ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/MomenYousri/Food-Rescue-AI.git
cd Food-Rescue-AI
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Prepare the Knowledge Base

Add the required PDF, TXT, or Markdown documents to:

```text
llm_data/knowledge_base/
```

### 5. Run the Application

```bash
streamlit run app.py
```

---

# 🚀 Usage

The project provides a workflow for food donation management and AI-powered knowledge retrieval.

1. Register food donation information through the application.
2. Organize donation records, quantities, pickup locations, and deadlines.
3. Load relevant knowledge documents into the knowledge base.
4. Run the Kaggle Notebook to process documents and generate embeddings.
5. Build the FAISS vector index.
6. Load the Qwen language model.
7. Submit a question to the RAG assistant.
8. Retrieve relevant document chunks and generate a context-aware answer.

The Notebook also provides an optional workflow for preparing instruction datasets and performing QLoRA fine-tuning.

---

# 📸 Demo

The project demo will showcase the following components:

* Food donation registration interface.
* Donation management dashboard.
* Knowledge base document processing.
* Text chunking and embedding generation.
* FAISS semantic search results.
* Qwen-powered RAG assistant.
* Streamlit application interface.

demonstration videos can be added here after successful execution.
 DEMO LINK https://drive.google.com/file/d/10lRO4eXyr4HlX0ZFOqCn2SJ_5pf3XOX4/view?usp=sharing
---

# 📈 Results

The project establishes an integrated MVP architecture combining food donation management with an LLM-powered RAG system.

The implemented development workflow covers:

* PDF, TXT, and Markdown document ingestion.
* Text cleaning and overlapping chunk generation.
* Multilingual embedding generation using `intfloat/multilingual-e5-small`.
* FAISS vector indexing and semantic retrieval.
* Integration with `Qwen/Qwen2.5-1.5B-Instruct`.
* Retrieval evaluation preparation using Recall@5 and MRR@5.
* An optional QLoRA fine-tuning pipeline.

Quantitative performance results and deployment outcomes will be added after execution and evaluation in the target environment.

---

# 🔮 Future Improvements

* Expand and verify the charity directory across Beheira Governorate.
* Develop intelligent donor-to-charity matching based on location and donation requirements.
* Add real-time donation notifications and pickup coordination.
* Improve Arabic conversational capabilities.
* Enhance retrieval accuracy using metadata filtering and reranking.
* Prepare high-quality datasets for QLoRA fine-tuning.
* Add model monitoring and response-quality evaluation.
* Deploy the platform to a persistent cloud hosting environment.

---

# 📚 About the Challenge

This project was developed as part of the [**Tips Hindawi**](https://www.tipshindawi.com/) **Challenge (June–July) 2026**.

[Tips Hindawi](https://www.tipshindawi.com/) is the internships department of [**Edrak for Ai**](https://edrak4ai.com/en), and the challenge encourages participants to build real-world projects, apply practical skills, and showcase their work through GitHub.

For more information about the challenge, training programs, and upcoming batches, visit the official [Tips Hindawi](https://www.tipshindawi.com/) website.

---

# 📄 License

This project is shared for educational and portfolio purposes.
