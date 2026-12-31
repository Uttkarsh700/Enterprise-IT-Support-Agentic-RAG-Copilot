
# ClearDesk — Agentic RAG IT Support Copilot

ClearDesk is an AI-powered IT support assistant built using Agentic Retrieval-Augmented Generation (RAG).

The project transforms a notebook-based Agentic RAG workflow into an interactive web application using LangGraph, FastAPI, Pinecone, Groq, HuggingFace, Tavily, HTML, CSS, and JavaScript.

---

## 1. Business Problem

Organizations maintain internal IT documentation covering:

- VPN configuration
- Password reset procedures
- Multi-factor authentication (MFA)
- Software installation policies
- Laptop troubleshooting
- IT security policies
- Service desk procedures

Employees often struggle to find the correct information, resulting in repetitive support requests and unnecessary delays.

Traditional chatbots may generate incorrect answers, while conventional search systems may retrieve irrelevant documents.

ClearDesk addresses this problem by retrieving, evaluating and using relevant evidence before generating an answer.

---

## 2. Project Objectives

- Retrieve information from a private knowledge base.
- Evaluate the quality of retrieved documents.
- Prioritize internal company knowledge.
- Perform public web searches when necessary and permitted.
- Evaluate external search results.
- Rewrite queries when retrieval fails.
- Prevent unnecessary retrieval loops.
- Generate evidence-based responses.
- Display source references and decision traces.
- Provide an interactive web interface.

---

## 3. System Architecture

```text
                 User
                   |
                   v
          HTML / CSS / JavaScript
                   |
                   v
               FastAPI
                   |
                   v
          LangGraph Agentic RAG
                   |
          +--------+--------+
          |                 |
          v                 v
     Private KB        Public Web
      Pinecone            Tavily
          |                 |
          +--------+--------+
                   |
                   v
              Groq LLM
                   |
                   v
           Grounded Response
```

---

## 4. Agentic RAG Workflow

```text
User Question
     |
     v
Route Question
     |
     +-- Greeting --> Direct Answer
     |
     v
Retrieve Private Knowledge
     |
     v
Grade Private Evidence
     |
     +-- Good --> Generate Private KB Answer
     |
     v
Weak Evidence
     |
     +-- Public Search Allowed?
     |         |
     |        Yes
     |         |
     |         v
     |    Tavily Web Search
     |         |
     |         v
     |    Grade Web Evidence
     |         |
     |         +-- Good --> Generate Web Answer
     |         |
     |        Weak
     |         |
     v         v
Rewrite Search Query
     |
     v
Retry Private Retrieval
     |
     v
Insufficient Evidence if Retry Fails
```

Unlike traditional RAG, ClearDesk dynamically decides which action to perform based on the current workflow state.

### Traditional RAG

```text
Question -> Retrieval -> Generation
```

### Agentic RAG

```text
Question
-> Routing
-> Retrieval
-> Evidence Evaluation
-> Conditional Decision
-> Web Search / Query Rewrite
-> Answer Generation
```

---

## 5. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | LLM and retrieval integration |
| LangGraph | Stateful agent workflow |
| Groq | Routing, grading, rewriting and generation |
| HuggingFace | Text embeddings |
| Pinecone | Vector database |
| Tavily | Public web search |
| Pydantic | Structured outputs and data validation |
| FastAPI | Backend REST API |
| Uvicorn | ASGI application server |
| HTML | Web interface structure |
| CSS | Interface styling |
| JavaScript | Frontend and backend communication |
| Pytest | API testing |

### Models

LLM:

openai/gpt-oss-20b (through Groq)

Embedding Model:

sentence-transformers/all-MiniLM-L6-v2

Embedding Dimension:

384

---

## 6. Project Structure

```text
ClearDesk_FastAPI_Starter/
│
├── engine.py
├── main.py
│
├── static/
│   └── index.html
│
├── tests/
│   └── test_api.py
│
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

### File Description

| File | Description |
|---|---|
| engine.py | Complete Agentic RAG workflow |
| main.py | FastAPI application and API endpoints |
| static/index.html | HTML, CSS and JavaScript interface |
| tests/test_api.py | Mocked API tests |
| .env.example | Environment variable template |
| requirements.txt | Python dependencies |
| .gitignore | Excludes sensitive and unnecessary files |
| README.md | Project documentation |

---

## 7. Knowledge Base Pipeline

The private knowledge base is prepared using the ClearDesk notebook.

```text
Company Documents
       |
       v
Document Loading
       |
       v
Text Chunking
       |
       v
HuggingFace Embeddings
       |
       v
Pinecone Vector Database
       |
       v
Similarity-Based Retrieval
```

Pinecone configuration:

- Index: cleardesk-demo-kb
- Namespace: northbridge-training-v1
- Embedding dimension: 384
- Retrieved documents: Top 4

The FastAPI application reconnects to the existing Pinecone index rather than uploading documents again.

---

## 8. Installation and Setup

### Step 1 — Create a Conda Environment

```bash
conda create -n cleardesk python=3.12 -y
conda activate cleardesk
```

### Step 2 — Install Dependencies

Navigate to the project directory.

```bash
pip install -r requirements.txt
```

### Step 3 — Configure Environment Variables

Create a `.env` file in the project root directory.

```env
GROQ_API_KEY=your_groq_api_key
PINECONE_API_KEY=your_pinecone_api_key
TAVILY_API_KEY=your_tavily_api_key

PINECONE_INDEX=cleardesk-demo-kb
PINECONE_NAMESPACE=northbridge-training-v1

GROQ_MODEL=openai/gpt-oss-20b
```

### Environment Variable Reference

| Variable | Description |
|---|---|
| GROQ_API_KEY | Groq LLM authentication |
| PINECONE_API_KEY | Pinecone authentication |
| TAVILY_API_KEY | Tavily search authentication |
| PINECONE_INDEX | Vector database index |
| PINECONE_NAMESPACE | Knowledge base namespace |
| GROQ_MODEL | Groq model identifier |

Never commit the `.env` file or expose API keys publicly.

### Step 4 — Prepare the Knowledge Base

Run the original ClearDesk notebook through the document ingestion and Pinecone indexing stages.

Ensure that the Pinecone index and namespace match the values in the `.env` file.

### Step 5 — Start the Application

```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Open the web application:

http://127.0.0.1:8000/

FastAPI Swagger documentation:

http://127.0.0.1:8000/docs

---

## 9. LangGraph Workflow Components

| Node | Responsibility |
|---|---|
| route_question | Classifies the user question |
| retrieve_kb | Retrieves private documents |
| grade_kb_evidence | Evaluates private evidence |
| search_web | Retrieves permitted public information |
| grade_web_evidence | Evaluates public evidence |
| rewrite_query | Improves the retrieval query |
| generate_from_kb | Generates a private KB answer |
| generate_from_web | Generates a public-source answer |
| direct_answer | Handles greetings |
| answer_insufficient | Handles insufficient evidence |

The workflow uses conditional edges to select the next node dynamically.

A maximum of one query rewrite is allowed. Public web search is attempted at most once for eligible questions.

---

## 10. API Endpoints

### GET /

Returns the ClearDesk web interface.

### GET /health

Checks the application status.

Example response:

```json
{
  "status": "ok",
  "service": "cleardesk"
}
```

### POST /ask

Receives a user question and executes the Agentic RAG workflow.

Example request:

```json
{
  "question": "How do I connect to the company VPN?"
}
```

Illustrative response:

```json
{
  "answer": "Follow the approved company VPN configuration instructions.",
  "source_used": "private_kb",
  "citations": [
    "company_it_handbook.md"
  ],
  "decision_trace": [
    "Router → kb",
    "Private KB retrieved 4 chunks",
    "Private evidence → good",
    "Answered from private IT KB"
  ]
}
```

### Response Fields

| Field | Description |
|---|---|
| answer | Generated response |
| source_used | Information source selected |
| citations | Retrieved source references |
| decision_trace | Workflow execution steps |

---

## 11. Demonstration Scenarios

### Scenario 1 — Private Knowledge Retrieval

Question:

How do I connect to the company VPN from home?

Expected workflow:

```text
Router
-> Private KB Retrieval
-> Good Evidence
-> Private KB Answer
```

### Scenario 2 — Company Security Policy

Question:

Can IT support ask me to share my MFA code?

Expected workflow:

```text
Router
-> Private KB Retrieval
-> Evidence Evaluation
-> Private KB Answer
```

### Scenario 3 — Public Web Search

Question:

What is the latest Microsoft Teams outage guidance?

Expected workflow when private evidence is insufficient and public evidence is good:

```text
Router
-> Private KB Retrieval
-> Weak Evidence
-> Tavily Search
-> Good Web Evidence
-> Web Answer
```

### Scenario 4 — Query Rewriting

Question:

My work communication application is not working properly.

Possible workflow:

```text
Router
-> Private KB Retrieval
-> Weak Evidence
-> Rewrite Query
-> Retry Private Retrieval
-> Answer or Insufficient Evidence
```

### Scenario 5 — Direct Conversation

Question:

Hello!

Expected workflow:

```text
Router
-> Direct Answer
```

### Scenario 6 — Insufficient Evidence

When reliable evidence cannot be identified within the permitted attempts, ClearDesk declines to provide an unsupported answer and recommends contacting the IT service desk.

---

## 12. Frontend Features

- Interactive question input
- API-based question submission
- Loading indicator
- AI-generated response
- Information source display
- Source references
- Expandable decision trace
- Error handling

The frontend communicates with the FastAPI backend using the JavaScript Fetch API.

---

## 13. Testing

Run the automated API tests:

```bash
pytest -q
```

The included tests use a mocked graph and do not require live API credentials.

They cover:

- Health endpoint
- Question submission
- Response structure
- Input validation

---

## 14. Security and Limitations

ClearDesk prioritizes private knowledge and restricts public web searches using keyword-based safeguards.

- Sensitive queries are not intentionally sent to Tavily.
- Retrieved documents are treated as evidence rather than instructions.
- Query retries are limited.
- Unsupported answers are avoided where possible.
- API credentials are stored in environment variables.

The current application is a local educational prototype. It does not include user authentication, role-based authorization, comprehensive data-loss prevention or production infrastructure.

Source references identify retrieved documents and URLs. They are not independently verified at the individual claim level.

Do not expose the current application publicly or connect confidential company documents without implementing additional security controls.

---

## 15. Key Learning Outcomes

This project demonstrates:

- Retrieval-Augmented Generation (RAG)
- Agentic RAG
- Vector embeddings and semantic search
- Structured LLM outputs
- Evidence grading
- Conditional routing
- Query rewriting
- LangGraph state management
- FastAPI backend development
- REST API integration
- Frontend development
- End-to-end AI application development

ClearDesk demonstrates how a notebook-based AI workflow can be transformed into a functional, interactive AI application.
