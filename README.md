# Network Security Tutor - Q&A Agent & Quiz Generator

An intelligent educational platform that combines Retrieval-Augmented Generation (RAG) with AI-powered quiz generation to help students learn network security concepts. The application provides interactive Q&A sessions and adaptive quizzes using course materials as the knowledge base.

## 🎯 Features

### 💬 Q&A Chatbot
- **Semantic Search**: Advanced vector search through course PDF documents using Qdrant
- **Context-Aware Responses**: AI-generated answers based on retrieved course materials
- **Source Citations**: Automatic source references with document names and page numbers
- **Web Search Fallback**: Automatic web search when course materials don't contain relevant information
- **Relevance Scoring**: Displays similarity scores for retrieved documents

### 🧠 Interactive Quiz Generator
- **Multiple Question Types**:
  - True/False questions
  - Multiple Choice (single answer)
  - Multiple Answer (select all that apply)
  - Open-ended questions with AI-powered grading
- **Customizable Topics**: Generate quizzes on specific network security topics
- **Instant Feedback**: Detailed explanations and feedback for each answer
- **Partial Credit**: Advanced grading system for multiple-answer questions
- **AI-Powered Grading**: Intelligent evaluation of open-ended responses

### 🎨 Modern Web Interface
- **Unified Dashboard**: Single application combining chatbot and quiz features
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Beautiful UI**: Modern gradient design with smooth animations
- **Interactive Elements**: Real-time feedback and visual indicators

## 🏗️ Architecture

### High-Level Overview

```
                    ┌─────────────┐
                    │    User     │
                    │  (Browser)  │
                    └──────┬──────┘
                           │
                           ▼
            ┌──────────────────────────┐
            │   FastAPI Web Server     │
            │    (unified_app.py)      │
            └──────┬───────────┬───────┘
                   │           │
         ┌─────────┘           └─────────┐
         │                               │
         ▼                               ▼
┌────────────────┐            ┌──────────────────┐
│   Chatbot      │            │   Quiz Generator │
│   Module       │            │     Module       │
└───────┬────────┘            └────────┬─────────┘
        │                               │
        └───────────────┬───────────────┘
                        │
        ┌───────────────┼───────────────┐
        │               │               │
        ▼               ▼               ▼
   ┌────────┐    ┌──────────┐    ┌──────────┐
   │Sentence│    │  Qdrant  │    │LM Studio │
   │Transform│   │ VectorDB │    │   LLM    │
   └────────┘    └──────────┘    └──────────┘
```

### Detailed System Architecture

#### Chatbot Flow (RAG Pipeline)

```
User Query
    │
    ▼
┌─────────────────────────────────────────────────────────┐
│         FastAPI: POST /query-form or /query             │
└───────────────────┬─────────────────────────────────────┘
                    │
                    ▼
        ┌───────────────────────┐
        │  SentenceTransformers │
        │   (all-MiniLM-L6-v2)  │
        │  Convert query →      │
        │  embedding vector     │
        └───────────┬───────────┘
                    │
                    ▼
        ┌───────────────────────┐
        │  Qdrant Vector Search │
        │  - Cosine similarity  │
        │  - Filter by          │
        │    threshold (≥0.40)  │
        │  - Return top chunks  │
        └───────────┬───────────┘
                    │
                    ▼
        ┌───────────────────────┐
        │  Retrieved Context    │
        │  - Document chunks    │
        │  - Page numbers       │
        │  - Source citations   │
        └───────────┬───────────┘
                    │
                    ▼
        ┌───────────────────────┐
        │  RAG Prompt           │
        │  System: "You are a   │
        │  Network Security     │
        │  Tutor..."            │
        │  Context: [retrieved] │
        │  User: [query]        │
        └───────────┬───────────┘
                    │
                    ▼
        ┌───────────────────────┐
        │  LM Studio LLM        │
        │  (Llama 3.1 8B)       │
        │  Generate answer      │
        │  based on context     │
        └───────────┬───────────┘
                    │
                    ▼
        ┌───────────────────────┐
        │  Response + Citations │
        │  Returned to user     │
        └───────────────────────┘
```

#### Quiz Generation Flow

```
User Request (topic optional)
    │
    ▼
┌─────────────────────────────────────────────────────────┐
│         FastAPI: POST /generate                         │
└───────────────────┬─────────────────────────────────────┘
                    │
                    ▼
        ┌───────────────────────┐
        │  LM Studio LLM        │
        │  Generate questions   │
        │  in JSON format       │
        │  (True/False, MCQ,    │
        │   Multiple Answer,    │
        │   Open-ended)         │
        └───────────┬───────────┘
                    │
                    ▼
        ┌───────────────────────┐
        │  Format & Display     │
        │  Questions to user    │
        └───────────────────────┘
                    │
        ┌───────────┴───────────┐
        │                       │
        ▼                       ▼
User Submits Answers     FastAPI: POST /submit-quiz
        │                       │
        └───────────┬───────────┘
                    │
                    ▼
        ┌───────────────────────┐
        │  Grading Logic        │
        │  - Exact match        │
        │    (True/False, MCQ)  │
        │  - Partial credit     │
        │    (Multiple Answer)  │
        │  - AI evaluation      │
        │    (Open-ended)       │
        └───────────┬───────────┘
                    │
                    ▼
        ┌───────────────────────┐
        │  Results + Feedback   │
        │  - Score              │
        │  - Explanations       │
        │  - Correct answers    │
        └───────────────────────┘
```

#### Data Ingestion Pipeline

```
PDF Documents (References/)
    │
    ▼
┌───────────────────────┐
│  PDF Processing       │
│  (pdfplumber/pypdf)   │
│  - Extract text       │
│  - Process page by    │
│    page               │
└───────────┬───────────┘
            │
            ▼
┌───────────────────────┐
│  Text Chunking        │
│  - One chunk per page │
│  - Store metadata     │
│    (doc name, pg #)   │
└───────────┬───────────┘
            │
            ▼
┌───────────────────────┐
│  Generate Embeddings  │
│  (SentenceTransformers│
│   all-MiniLM-L6-v2)   │
│  - Convert text →     │
│    vector (384-dim)   │
└───────────┬───────────┘
            │
            ▼
┌───────────────────────┐
│  Store in Qdrant      │
│  (Data_insertion_     │
│   qdrant.py)          │
│  - Vector + metadata  │
│  - UUID for each      │
│    document chunk     │
└───────────────────────┘
```

### Component Details

- **FastAPI Server**: Handles HTTP requests, routes, and template rendering
- **Qdrant Vector DB**: Stores document embeddings with metadata for semantic search (384-dimensional vectors, cosine similarity)
- **SentenceTransformers**: Converts text to dense vector embeddings (all-MiniLM-L6-v2 for chatbot, multi-qa-MiniLM-L6-cos-v1 for quiz)
- **LM Studio**: Local LLM server for generating answers and quiz questions (Meta Llama 3.1 8B Instruct model)
- **Jinja2 Templates**: Server-side HTML rendering for the web interface
- **PDF Processing**: pdfplumber/pypdf for document text extraction and chunking

## 📋 Prerequisites

- **Python 3.8+**
- **LM Studio** (with Meta Llama 3.1 8B Instruct model loaded)
- **Qdrant** (vector database)
- **GPU** (recommended for faster LLM inference)

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd Q-A-Tutor-Agent-main
```

### 2. Install Python Dependencies

```bash
pip install fastapi uvicorn
pip install sentence-transformers
pip install qdrant-client
pip install pdfplumber pypdf
pip install jinja2
pip install requests
```

### 3. Set Up LM Studio

1. Download and install [LM Studio](https://lmstudio.ai/)
2. Download the **Meta Llama 3.1 8B Instruct** model
3. Start the LM Studio server:
   - Click "Local Server" in LM Studio
   - Ensure it's running on `http://localhost:1234` (or update the URL in scripts)
   - Verify the model is loaded

### 4. Set Up Qdrant Vector Database

```bash
# Using Docker (recommended)
docker pull qdrant/qdrant
docker run -p 6333:6333 qdrant/qdrant

# Or install locally (client already installed in step 2)
# The Qdrant client is included in the dependencies above
```

### 5. Configure Environment Variables (Optional)

```bash
# For web search fallback (optional)
export SERPAPI_API_KEY="your_serpapi_key"
```

### 6. Initialize Database and Load Documents

```bash
# Initialize Qdrant collection
python Scripts/initialise_qdrant.py

# Load PDF documents from References/ folder
python Scripts/Data_insertion_qdrant.py
```

## 🎮 Usage

### Running the Unified Application

The unified application combines both chatbot and quiz features:

```bash
python Scripts/unified_app.py
```

The server will start at `http://127.0.0.1:7860`

### Running Individual Applications

#### Chatbot Only:

```bash
python Scripts/chatbot_application.py
```

#### Quiz Generator Only:

```bash
python Scripts/Quiz_Agent.py
```

### Using the Application

1. **Q&A Chatbot**:
   - Navigate to the Chatbot tab
   - Enter your question in the text area
   - Click "Ask Question"
   - View the AI-generated response with source citations

2. **Quiz Generator**:
   - Navigate to the Quiz tab
   - Optionally specify a topic (e.g., "firewalls", "encryption")
   - Click "Generate 5 Questions"
   - Answer the questions and submit
   - Review your results with explanations

## 📁 Project Structure

```
Q-A-Tutor-Agent-main/
├── Scripts/
│   ├── unified_app.py              # Main unified application (recommended)
│   ├── chatbot_application.py      # Standalone chatbot
│   ├── Quiz_Agent.py               # Standalone quiz generator
│   ├── Data_insertion_qdrant.py    # Load PDFs into Qdrant
│   └── initialise_qdrant.py        # Initialize Qdrant collection
├── templates/
│   ├── unified.html                # Unified application UI
│   ├── index.html                  # Chatbot UI
│   └── quiz.html                   # Quiz UI
├── References/
│   └── *.pdf                       # Course PDF documents
└── README.md                       # This file
```

## ⚙️ Configuration

### Key Configuration Options

In the script files, you can modify:

- **LM Studio URL**: Default is `http://localhost:1234/v1/chat/completions`
- **Vector Database Host/Port**: Qdrant default is `localhost:6333`
- **Collection Name**: `network_security_docs` (Qdrant)
- **Relevance Threshold**: `0.40` (adjust to filter less relevant documents)
- **Number of Quiz Questions**: Default is `5`
- **Embedding Models**:
  - Chatbot: `all-MiniLM-L6-v2`
  - Quiz: `multi-qa-MiniLM-L6-cos-v1`

### Example Configuration Changes

```python
# In unified_app.py or chatbot_application.py
LMSTUDIO_URL = "http://localhost:1234/v1/chat/completions"
LMSTUDIO_MODEL = "meta-llama-3.1-8b-instruct"
QDRANT_HOST = "localhost"
QDRANT_PORT = 6333
RELEVANCE_THRESHOLD = 0.40  # Adjust based on your needs
NUM_QUESTIONS = 5  # Number of quiz questions
```

## 🔧 API Endpoints

### Unified Application (`unified_app.py`)

- `GET /` - Homepage with feature overview
- `GET /chatbot` - Chatbot interface
- `GET /quiz` - Quiz interface
- `POST /query-form` - Submit chatbot query (form)
- `POST /query` - Submit chatbot query (JSON API)
- `POST /generate` - Generate quiz questions
- `POST /submit-quiz` - Submit quiz answers for grading

### Example API Usage

```python
# Chatbot Query (JSON)
POST /query
{
    "prompt": "What is a firewall?"
}

# Response
{
    "response": "A firewall is...",
    "source": "📄 document.pdf (Pg 10) — Score: 0.85"
}
```

## 🛠️ Technology Stack

- **Backend Framework**: FastAPI
- **Vector Database**: Qdrant
- **Embedding Models**: SentenceTransformers
- **LLM**: Meta Llama 3.1 8B Instruct (via LM Studio)
- **PDF Processing**: pdfplumber, pypdf
- **Templates**: Jinja2
- **Web Server**: Uvicorn
- **Web Search**: SerpAPI (fallback)

## 📚 How It Works

### Q&A Chatbot Flow:

1. User submits a question
2. Question is embedded using SentenceTransformers
3. Vector similarity search in Qdrant
4. Top relevant document chunks are retrieved
5. Context is passed to LLM (LM Studio) with system prompt
6. LLM generates answer based on retrieved context
7. Response and source citations are returned to user

### Quiz Generation Flow:

1. User specifies topic (optional)
2. LLM generates questions in JSON format
3. Questions are formatted and displayed
4. User submits answers
5. Answers are graded (exact match or AI evaluation for open-ended)
6. Results with explanations are displayed

## 🔍 Troubleshooting

### Common Issues:

1. **LM Studio Connection Error**:
   - Ensure LM Studio server is running
   - Check the URL matches your LM Studio configuration
   - Verify the model is loaded

2. **Qdrant Connection Error**:
   - Ensure Qdrant is running: `docker ps` or check service
   - Verify host and port in configuration
   - Check firewall settings

3. **No Documents Found**:
   - Run the data insertion script first
   - Verify PDF files are in the `References/` folder
   - Check collection name matches in all scripts

4. **Low Quality Answers**:
   - Adjust `RELEVANCE_THRESHOLD` (lower = more results, higher = better quality)
   - Ensure documents are properly loaded
   - Check if relevant documents exist in your PDF collection

5. **Embedding Model Download Issues**:
   - Models download automatically on first use
   - Ensure internet connection is available
   - Check disk space (models are ~100-200MB)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project appears to be for educational purposes. Please check with the original authors for licensing information.

## 🙏 Acknowledgments

- **LM Studio** for providing local LLM inference
- **Qdrant** for vector database solution
- **SentenceTransformers** for embedding models
- **FastAPI** for the web framework

## 📝 Notes

- The application uses local LLM inference via LM Studio, ensuring data privacy
- GPU acceleration is recommended for faster response times
- PDF documents are processed page-by-page for granular retrieval
- Web search fallback requires SerpAPI key (optional)

---

**For questions or issues, please open an issue on GitHub.**

