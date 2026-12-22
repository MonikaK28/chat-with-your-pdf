# 📄 Chat with Your PDF

An AI-powered PDF Question Answering System that allows users to upload PDF documents and ask questions about their content using Natural Language Processing (NLP), semantic search, and Large Language Models (LLMs).

Instead of manually searching through lengthy documents, users can simply ask questions and receive relevant, context-based answers.


🚀 Live Demo

Try the deployed application here:

👉 Chat with Your PDF – https://chat-with-your-pdf-h2324as6rqgwugftfgqhgs.streamlit.app/

Upload a PDF, ask questions about its content, and receive context-based answers using Retrieval-Augmented Generation (RAG).

    
## ✨ Features

- **PDF Upload:** Upload PDF documents through an interactive Streamlit interface.
- **Text Extraction:** Extract text from PDF documents using PyMuPDF.
- **Text Chunking:** Divide extracted content into smaller chunks with overlapping text to preserve context.
- **Semantic Search:** Generate text embeddings using the Sentence Transformers model.
- **Vector Database:** Store and retrieve relevant document chunks using ChromaDB.
- **AI-Powered Answers:** Use the Groq API and LLMs to generate natural language responses.
- **Context-Based Responses:** Generate answers using retrieved information from the uploaded document.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Interactive web interface |
| PyMuPDF | PDF text extraction |
| Sentence Transformers | Text embedding generation |
| all-MiniLM-L6-v2 | Sentence embedding model |
| ChromaDB | Vector storage and similarity search |
| Groq API | LLM-powered answer generation |

## ⚙️ How It Works

1. **Upload PDF:** The user uploads a PDF document.
2. **Text Extraction:** PyMuPDF extracts text from the document.
3. **Text Chunking:** Extracted text is divided into chunks of 500 characters with a 50-character overlap.
4. **Embedding Generation:** Sentence Transformers converts each chunk into numerical embeddings.
5. **Vector Storage:** Embeddings and their corresponding text chunks are stored in ChromaDB.
6. **Semantic Retrieval:** When a user asks a question, the system generates its embedding and retrieves the three most relevant chunks.
7. **Answer Generation:** The retrieved context and question are sent to the Groq API.
8. **Display Answer:** The generated response is displayed through the Streamlit interface.

## 📂 Project Structure

```text
chat-with-your-pdf/
│
├── app.py
│   └── Main Streamlit application
│
├── requirements.txt
│   └── Project dependencies
│
└── README.md
    └── Project documentation
```

## 🚀 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/MonikaK28/chat-with-your-pdf.git
```

### 2. Navigate to the Project Directory

```bash
cd chat-with-your-pdf
```

### 3. Create a Virtual Environment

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

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure the Groq API Key

Obtain an API key from [Groq Console](https://console.groq.com/).

Create a `.streamlit/secrets.toml` file in the project directory:

```toml
GROQ_API_KEY = "your_groq_api_key"
```

Replace the placeholder with your actual API key.

**Important:** Never upload your API key or secrets file to GitHub.

### 6. Run the Application

```bash
streamlit run app.py
```

The application will open in your browser.

## 💡 Usage

1. Launch the application.
2. Upload a PDF document.
3. Wait for the document to be processed and indexed.
4. Enter a question related to the uploaded document.
5. Receive an AI-generated answer based on the retrieved document content.

## 🎯 Project Objective

The objective of this project is to demonstrate how NLP, semantic search, vector databases, and Large Language Models can be integrated to build an intelligent document question-answering application.

It simplifies document interaction by allowing users to retrieve information through natural language queries instead of manually searching through pages of text.

## 🔮 Future Enhancements

- Support for multiple PDF uploads.
- Conversation history and contextual follow-up questions.
- Improved document processing and retrieval accuracy.
- Support for additional document formats.
- Persistent vector database storage.
- Source references for generated answers.

## 👩‍💻 Author

**Monika K**

B.Tech – Artificial Intelligence and Machine Learning

[GitHub](https://github.com/MonikaK28)

---

⭐ If you find this project interesting, consider giving the repository a star!
