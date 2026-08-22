# AI IT Support Assistant Documentation

> **AI IT Support Assistant** — LangGraph + Streamlit + PostgreSQL + Ollama  
> Consolidated evaluator-focused documentation covering the project overview, architecture, setup, workflows, data model, and design decisions.

---

## Project Title

**AI IT Support Assistant**

**Technology:** LangGraph + Streamlit + PostgreSQL + Ollama

---

## Problem Statement

Employees need fast help for common IT issues such as:

- VPN access and troubleshooting
- Ticket status lookup
- New support ticket creation
- Employee-related support information
- System/service status

The assistant must:

- Route user intent correctly
- Validate required inputs
- Prevent duplicate ticket creation
- Perform controlled database operations
- Provide clear and grounded responses

---

## Solution Overview

The AI IT Support Assistant combines an LLM with deterministic business logic and database-backed tools.

### Key capabilities

- Stateful LangGraph orchestration with conditional routing
- Streamlit chat interface
- PostgreSQL-backed tools for knowledge, employee, ticket, and system-status operations
- Local Ollama model for intent classification and response generation
- SentenceTransformer-based semantic retrieval
- Lexical fallback for retrieval robustness
- Validation gates before ticket write operations
- Grounded responses based on tool/database results

---

# Architecture

## Architecture Flow Diagram

```mermaid
flowchart TD
    U[User Message in Streamlit] --> A[app.py]
    A --> S[ITSupportAgent.handle_message]
    S --> G[LangGraph Compiled Workflow]

    G --> C[Capture Context Node]
    C --> D[Intent Decision Node]

    D -->|knowledge_search| K[Knowledge Tool]
    D -->|employee_lookup| E[Employee Tool]
    D -->|ticket_lookup| V1[Lookup Validation]
    D -->|ticket_creation| V2[Creation Validation]
    D -->|ticket_update| V3[Update Validation]
    D -->|system_status| SS[System Status Tool]
    D -->|small_talk| R[Response Node]

    V1 -->|valid| TL[Ticket Lookup Tool]
    V1 -->|missing or invalid fields| R

    V2 -->|employee valid and no duplicate| TC[Ticket Creation Tool]
    V2 -->|missing fields or duplicate| R

    V3 -->|ticket exists| TU[Ticket Update Tool]
    V3 -->|ticket missing or invalid| R

    K --> DB1[(knowledge_base)]
    E --> DB2[(employees)]
    TL --> DB3[(tickets)]
    TC --> DB3
    TU --> DB3
    SS --> DB4[(system_status)]

    DB1 --> R
    DB2 --> R
    DB3 --> R
    DB4 --> R

    R --> L[Grounded Response Generator]
    L --> A2[Assistant Text + Table Output]
```

---

## Architecture Components

| Component | Responsibility |
|---|---|
| Streamlit UI | Captures user messages and displays assistant responses |
| `app.py` | Application entry point |
| `ITSupportAgent` | Main agent interface |
| LangGraph | Stateful workflow orchestration |
| Intent Decision | Determines the required support operation |
| Validation Nodes | Validate required information before database writes |
| Knowledge Tool | Searches IT support knowledge |
| Employee Tool | Looks up employee information |
| Ticket Tools | Look up, create, and update support tickets |
| System Status Tool | Retrieves service/system status |
| Ollama | Runs the local LLM |
| PostgreSQL | Stores application data |
| SentenceTransformer | Generates embeddings for semantic retrieval |
| Response Generator | Produces grounded user-facing responses |

---

# Conversation State

## Conversation State Diagram

```mermaid
stateDiagram-v2
    [*] --> AwaitingUserMessage

    AwaitingUserMessage --> CaptureContext: message received
    CaptureContext --> DecideIntent

    DecideIntent --> KnowledgeSearch: knowledge_search
    DecideIntent --> EmployeeLookup: employee_lookup
    DecideIntent --> TicketLookupValidation: ticket_lookup
    DecideIntent --> TicketCreationValidation: ticket_creation
    DecideIntent --> TicketUpdateValidation: ticket_update
    DecideIntent --> SystemStatus: system_status
    DecideIntent --> SmallTalk: small_talk

    KnowledgeSearch --> ComposeResponse
    EmployeeLookup --> ComposeResponse
    SystemStatus --> ComposeResponse
    SmallTalk --> ComposeResponse

    TicketLookupValidation --> ComposeResponse: missing fields
    TicketLookupValidation --> TicketLookup: valid
    TicketLookup --> ComposeResponse

    TicketCreationValidation --> ComposeResponse: missing fields or duplicate
    TicketCreationValidation --> TicketCreation: valid
    TicketCreation --> ComposeResponse

    TicketUpdateValidation --> ComposeResponse: invalid ticket
    TicketUpdateValidation --> TicketUpdate: valid
    TicketUpdate --> ComposeResponse

    ComposeResponse --> AwaitingUserMessage
```

---

# Data Model

## Entity Relationship Diagram

```mermaid
erDiagram
    EMPLOYEES ||--o{ TICKETS : owns

    EMPLOYEES {
        string employee_id PK
        string name
        string department
        string email
        string location
    }

    TICKETS {
        string ticket_id PK
        string employee_id FK
        string summary
        string category
        string priority
        string status
        datetime created_at
        datetime updated_at
        string[] notes
    }

    KNOWLEDGE_BASE {
        string article_id PK
        string title
        string[] tags
        string content
        date last_updated
    }

    SYSTEM_STATUS {
        string service PK
        string status
        datetime updated_at
    }
```

---

## Data Stores

### `employees`

Contains employee information required for employee lookup and ticket operations.

### `tickets`

Stores IT support tickets, their status, priority, ownership, timestamps, and notes.

### `knowledge_base`

Contains support articles used to answer knowledge-related questions.

### `system_status`

Contains the current status of supported IT services.

---

# Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.10+ | Application development |
| LangGraph | Stateful agent orchestration |
| LangChain | LLM and tool integration |
| `langchain-ollama` | Ollama integration |
| Ollama | Local LLM execution |
| Streamlit | Chat user interface |
| PostgreSQL | Persistent data storage |
| SQLAlchemy | Database abstraction |
| psycopg | PostgreSQL connectivity |
| sentence-transformers | Semantic retrieval |
| unittest | Automated testing |

---

# Project Structure

```text
capstone/
├── app.py
├── README.md
├── ARCHITECTURE.md
├── db/
│   └── init.sql
├── data/
│   └── *.json
├── src/
│   └── *.py
└── tests/
    └── test_agent_graph.py
```

---

# Setup Instructions

## 1. Create Virtual Environment

### Windows PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### Linux / macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
```

---

## 2. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

---

## 3. Create and Initialize PostgreSQL Database

Create the `it_support` database and execute:

```bash
psql -U postgres -d it_support -f db/init.sql
```

The initialization script should create the required tables and load the sample data.

---

## 4. Start Ollama

```bash
ollama serve
```

---

## 5. Pull the Required Model

```bash
ollama pull gemma4:latest
```

---

## 6. Configure Environment

Create `.env` based on `.env.example`.

Example:

```env
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=gemma4:latest
POSTGRES_DSN=postgresql://postgres:postgres@localhost:5432/it_support
SHOW_TRACE=false
```

---

## 7. Start the Application

```bash
streamlit run app.py
```

The Streamlit interface will then be available locally.

---

# Environment Variables

| Variable | Default | Description |
|---|---|---|
| `OLLAMA_BASE_URL` | `http://localhost:11434` | Ollama server endpoint |
| `OLLAMA_MODEL` | `gemma4:latest` | Local LLM model |
| `POSTGRES_DSN` | — | PostgreSQL connection string |
| `SHOW_TRACE` | `false` | Enables agent trace/debug output |

---

# Intent Routing

The assistant supports the following logical intents:

| Intent | Purpose |
|---|---|
| `knowledge_search` | Search IT support knowledge |
| `employee_lookup` | Retrieve employee information |
| `ticket_lookup` | Retrieve ticket information/status |
| `ticket_creation` | Create a new support ticket |
| `ticket_update` | Update an existing ticket |
| `system_status` | Check supported IT service status |
| `small_talk` | Handle conversational messages |

---

# Validation and Safety

Validation is performed before database write operations.

## Ticket Lookup

The workflow validates the required information before querying ticket data.

```mermaid
flowchart TD
    A[User requests ticket status] --> B[Ticket Lookup Validation]
    B -->|Required information missing| C[Ask user for information]
    B -->|Valid input| D[Ticket Lookup]
    D --> E[Grounded Response]
```

## Ticket Creation

Ticket creation requires employee validation and duplicate checking.

```mermaid
flowchart TD
    A[User requests new ticket] --> B[Creation Validation]
    B -->|Employee invalid| C[Request valid employee information]
    B -->|Required fields missing| D[Request missing information]
    B -->|Duplicate detected| E[Inform user of existing ticket]
    B -->|Valid and no duplicate| F[Create Ticket]
    F --> G[Return Ticket ID]
```

## Ticket Update

Ticket updates require the target ticket to exist.

```mermaid
flowchart TD
    A[User requests ticket update] --> B[Update Validation]
    B -->|Ticket missing or invalid| C[Ask for valid ticket]
    B -->|Ticket exists| D[Update Ticket]
    D --> E[Grounded Response]
```

---

# Retrieval Strategy

The knowledge retrieval layer uses semantic similarity to find relevant support articles.

### Primary retrieval

SentenceTransformer embeddings are used to identify semantically similar knowledge articles.

### Fallback retrieval

A lexical search fallback is used when semantic retrieval does not provide a sufficiently relevant result.

```mermaid
flowchart TD
    A[User Knowledge Query] --> B[Generate Query Embedding]
    B --> C[Semantic Search]
    C --> D{Relevant Result?}

    D -->|Yes| E[Return Knowledge Articles]
    D -->|No| F[Lexical Search]
    F --> G[Return Matching Articles]

    E --> H[Grounded Response]
    G --> H
```

---

# Sample Inputs and Outputs

## Knowledge Search

**Input**

> How do I reset my VPN password?

**Output**

KB-guided response with article reference, for example `KB-001`.

---

## Ticket Lookup

**Input**

> What is the status of my laptop issue? EMP1024

**Output**

Latest ticket status with structured table output.

---

## Ticket Creation

**Input**

> My VPN is not working. Please raise a ticket. EMP3001

**Output**

Ticket creation confirmation with generated ticket ID.

---

# Example User Journey

```mermaid
sequenceDiagram
    participant U as User
    participant UI as Streamlit
    participant A as ITSupportAgent
    participant G as LangGraph
    participant L as Ollama
    participant DB as PostgreSQL

    U->>UI: Submit support request
    UI->>A: handle_message()
    A->>G: Start workflow

    G->>L: Determine intent
    L-->>G: Intent + parameters

    G->>DB: Validate/query data
    DB-->>G: Tool result

    G->>L: Generate grounded response
    L-->>G: Response

    G-->>A: Final state
    A-->>UI: Text + table
    UI-->>U: Display response
```

---

# Key Design Decisions

## 1. Rule-First Routing + LLM Fallback

Known patterns can be handled deterministically while the LLM provides flexibility for natural-language requests.

This provides a balance between:

- Predictability
- Flexibility
- Reduced hallucination risk
- Better control over business operations

---

## 2. Stateful Workflow

LangGraph maintains workflow state so that the assistant can retain relevant information during a conversation.

Examples include:

- Employee ID
- Pending intent
- Previously collected fields
- Tool results

---

## 3. Validation Gates

All database write operations pass through validation nodes before execution.

This prevents:

- Invalid employee references
- Missing required fields
- Duplicate tickets
- Invalid ticket updates

---

## 4. Grounded Responses

The response generator uses the results returned by tools and database operations.

The assistant should not invent:

- Ticket IDs
- Ticket statuses
- Employee information
- Knowledge article content
- System status

---

# Testing

Automated tests are located under:

```text
tests/
└── test_agent_graph.py
```

Run tests using:

```bash
python -m unittest discover -s tests -v
```

---

# Limitations

- Intent classification can be improved with a larger evaluation dataset.
- Authentication and authorization are outside the local demo scope.
- Ticket ID generation is basic for local usage.
- The local LLM's classification quality depends on the selected model.
- The knowledge base is limited to the available sample content.

---

# Evaluator Focus Areas

The project demonstrates the following capabilities:

| Area | Demonstrated Capability |
|---|---|
| Agentic AI | Stateful LangGraph workflow |
| Conditional Graph | Intent-based routing |
| Local LLM | Ollama integration |
| Tool Calling | Database-backed operations |
| RAG | Semantic + lexical retrieval |
| Memory/State | Conversation state |
| Guardrails | Validation before writes |
| Database | PostgreSQL persistence |
| UI | Streamlit chat interface |
| Testing | Automated unit tests |
| Observability | Optional trace output |

---

# Repository Documentation

For implementation-level details, refer to:

- `README.md`
- `ARCHITECTURE.md`
- `app.py`
- `src/`
- `db/init.sql`
- `tests/`

---

## Conclusion

The AI IT Support Assistant combines a local LLM with a controlled, stateful agent workflow. LangGraph provides orchestration and conditional routing, PostgreSQL provides persistent enterprise-style data operations, and Ollama enables local LLM execution.

The architecture emphasizes **grounded responses, validation before write operations, deterministic safeguards, and explainable workflow routing**, making the solution suitable as a compact Agentic AI demonstration.
