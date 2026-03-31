<![CDATA[<div align="center">

# 🧪 AI Test Case Generator

### Automated QA Test Case Generation using Langflow, Groq LLM & AstraDB

[![Langflow](https://img.shields.io/badge/Built%20with-Langflow-blueviolet?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMjQiIGhlaWdodD0iMjQiIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48cGF0aCBkPSJNMTIgMkw0IDdWMTdMMTIgMjJMMjAgMTdWN0wxMiAyWiIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIi8+PC9zdmc+)](https://www.langflow.org/)
[![Groq](https://img.shields.io/badge/LLM-Groq-orange?style=for-the-badge)](https://groq.com/)
[![AstraDB](https://img.shields.io/badge/Vector%20DB-AstraDB-blue?style=for-the-badge)](https://www.datastax.com/products/datastax-astra)

---

*An AI-powered, multi-stage Langflow pipeline that generates, stores, and retrieves structured QA test cases from feature requirements and Jira tickets using Groq LLM and AstraDB vector search.*

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Architecture](#-architecture)
- [Stage Breakdown](#-stage-breakdown)
  - [Stage 1 – Basic Test Case Generation](#stage-1--basic-test-case-generation)
  - [Stage 2 – Jira-Based Generation & Storage](#stage-2--jira-based-generation--storage)
  - [Stage 3 – RAG Playground Chat](#stage-3--rag-playground-chat)
- [Tech Stack](#-tech-stack)
- [Prerequisites](#-prerequisites)
- [How to Run](#-how-to-run)
- [Project Structure](#-project-structure)
- [Demo](#-demo)

---

## 🔍 Overview

Manual test case creation is time-consuming and error-prone. This project solves that by building an **end-to-end AI pipeline** in **Langflow** that:

1. **Generates** structured test cases from plain-text feature requirements
2. **Ingests** test cases from Jira ticket descriptions and stores them in a vector database
3. **Retrieves** relevant test cases on-demand through an interactive **RAG-powered chat** interface

Each stage progressively adds capability — from simple generation, to persistent storage, to intelligent retrieval.

---

## 🏗 Architecture

### End-to-End System Flow

```mermaid
flowchart TB
    subgraph STAGE1["🟢 Stage 1 — Generate"]
        A1["📝 Text Input<br/>(Feature Requirement)"] --> B1["📋 Prompt Template"]
        B1 --> C1["🤖 Groq LLM"]
        C1 --> D1["🔄 Type Converter"]
        D1 --> E1["💾 AstraDB<br/>(Store)"]
    end

    subgraph STAGE2["🔵 Stage 2 — Jira Ingest"]
        A2["📝 Text Input<br/>(Jira Ticket)"] --> B2["📋 Prompt Template"]
        B2 --> C2["🤖 Groq LLM"]
        C2 --> D2["🔄 Type Converter"]
        D2 --> E2["💾 AstraDB<br/>(Store)"]
    end

    subgraph STAGE3["🟣 Stage 3 — RAG Chat"]
        A3["💬 Chat Input<br/>(User Query)"] --> B3["🔄 Type Converter"]
        B3 --> C3["🔍 AstraDB<br/>(Search)"]
        C3 --> D3["🔄 Type Converter"]
        D3 --> E3["📋 Prompt Template"]
        E3 --> F3["🤖 Groq LLM"]
        F3 --> G3["🔄 Type Converter"]
        G3 --> H3["💬 Chat Output"]
    end

    STAGE1 -. "vectors stored" .-> STAGE3
    STAGE2 -. "vectors stored" .-> STAGE3

    style STAGE1 fill:#1a3a2a,stroke:#4ade80,stroke-width:2px,color:#fff
    style STAGE2 fill:#1a2a3a,stroke:#60a5fa,stroke-width:2px,color:#fff
    style STAGE3 fill:#2a1a3a,stroke:#c084fc,stroke-width:2px,color:#fff
```

---

## 🧩 Stage Breakdown

### Stage 1 — Basic Test Case Generation

> **Goal:** Take a plain-text feature requirement and generate 5 structured test cases using AI.

```mermaid
flowchart LR
    A["📝 Text Input"] -->|"Feature: Login with OTP\nAcceptance Criteria:\n- OTP sent to phone\n- OTP expires in 2 min\n- Retry allowed 3 times"| B["📋 Prompt Template"]
    B -->|"You are a QA expert.\nGenerate 5 test cases..."| C["🤖 Groq LLM"]
    C --> D["🔄 Type Converter"]
    D --> E["💾 AstraDB"]

    style A fill:#065f46,stroke:#34d399,color:#fff
    style B fill:#92400e,stroke:#fbbf24,color:#fff
    style C fill:#7c2d12,stroke:#fb923c,color:#fff
    style D fill:#1e3a5f,stroke:#60a5fa,color:#fff
    style E fill:#312e81,stroke:#818cf8,color:#fff
```

**Prompt Template:**
```
You are a QA expert.
Generate 5 test cases from this requirement:
{input}

Each test case must include:
- ID
- Title
- Steps
- Expected Result
- Type (Positive/Negative/Edge)
```

**Groq Constraints:**
- Generate ONLY 5 test cases
- Each test case must be SHORT (max 3 lines)

| Component | Purpose |
|---|---|
| **Text Input** | Accepts feature requirements in plain text |
| **Prompt Template** | Structures the AI prompt with `{input}` variable |
| **Groq LLM** | Generates test cases using the Groq API |
| **Type Converter** | Converts `Message` → `Data` format |
| **AstraDB** | Stores generated test cases as vectors |

---

### Stage 2 — Jira-Based Generation & Storage

> **Goal:** Generate test cases from Jira ticket descriptions with stricter rules and store in AstraDB.

```mermaid
flowchart LR
    A["📝 Jira Text Input"] -->|"User should be able\nto change password"| B["📋 Prompt Template"]
    B -->|"You are a QA expert.\nGenerate 5 test cases\nfor this JIRA ticket..."| C["🤖 Groq LLM"]
    C --> D["🔄 Type Converter"]
    D --> E["💾 AstraDB"]

    style A fill:#065f46,stroke:#34d399,color:#fff
    style B fill:#92400e,stroke:#fbbf24,color:#fff
    style C fill:#7c2d12,stroke:#fb923c,color:#fff
    style D fill:#1e3a5f,stroke:#60a5fa,color:#fff
    style E fill:#312e81,stroke:#818cf8,color:#fff
```

**Enhanced Prompt Template:**
```
You are a QA expert.
Generate 5 test cases for the following JIRA ticket:
{input}

If context is empty or no relevant data found, respond:
"No test cases found"

Rules:
- Keep each test case concise
- Include: ID, Steps, Expected Result
- Keep total response under 300 words
```

**Key Differences from Stage 1:**
| Feature | Stage 1 | Stage 2 |
|---|---|---|
| Input Source | Plain-text requirement | Jira ticket description |
| Word Limit | None | 300 words max |
| Empty Handling | None | Returns "No test cases found" |
| Fields | ID, Title, Steps, Result, Type | ID, Steps, Expected Result |

---

### Stage 3 — RAG Playground Chat

> **Goal:** Interactive chat interface that retrieves and filters stored test cases using RAG (Retrieval-Augmented Generation).

```mermaid
flowchart LR
    A["💬 Chat Input"] -->|"give me only positive\ntest cases for login"| B["🔄 Type Converter"]
    B --> C["🔍 AstraDB\n(Vector Search)"]
    C --> D["🔄 Type Converter"]
    D -->|"context"| E["📋 Prompt Template"]
    E --> F["🤖 Groq LLM"]
    F --> G["🔄 Type Converter"]
    G --> H["💬 Chat Output"]

    style A fill:#065f46,stroke:#34d399,color:#fff
    style B fill:#1e3a5f,stroke:#60a5fa,color:#fff
    style C fill:#312e81,stroke:#818cf8,color:#fff
    style D fill:#1e3a5f,stroke:#60a5fa,color:#fff
    style E fill:#92400e,stroke:#fbbf24,color:#fff
    style F fill:#7c2d12,stroke:#fb923c,color:#fff
    style G fill:#1e3a5f,stroke:#60a5fa,color:#fff
    style H fill:#14532d,stroke:#4ade80,color:#fff
```

**RAG Prompt Template (Strict Rules):**
```
You are a QA expert.
Use ONLY the provided context to answer.

Context:
{context}

User Query:
{input}

STRICT RULES:
- Identify the type of test cases requested (Positive / Negative / Edge / All)
- Return ONLY the requested type
- DO NOT include any other types
- If requested type is not found, say: "No matching test cases found"
```

**How RAG Works Here:**

```mermaid
sequenceDiagram
    participant User as 👤 User
    participant Chat as 💬 Chat Input
    participant AstraDB as 🔍 AstraDB
    participant LLM as 🤖 Groq LLM
    participant Output as 💬 Chat Output

    User->>Chat: "Give me positive test cases for login"
    Chat->>AstraDB: Vector similarity search
    AstraDB-->>LLM: Retrieved test case context
    Note over LLM: Filters by type:<br/>Positive only
    LLM-->>Output: Filtered test cases
    Output-->>User: TC001: Successful Login with OTP<br/>TC004: OTP Sent to Phone
```

---

## 🛠 Tech Stack

| Technology | Role |
|---|---|
| **[Langflow](https://www.langflow.org/)** | Visual flow builder for orchestrating AI pipelines |
| **[Groq](https://groq.com/)** | Ultra-fast LLM inference (LLaMA-based models) |
| **[AstraDB](https://www.datastax.com/products/datastax-astra)** | Serverless vector database for storing & searching test cases |
| **Prompt Engineering** | Structured prompts for consistent, typed test case output |
| **RAG** | Retrieval-Augmented Generation for context-aware chat responses |

---

## ✅ Prerequisites

Before running this project, ensure you have:

1. **Langflow** installed locally or access to [Langflow Cloud](https://www.langflow.org/)
2. **Groq API Key** — Sign up at [console.groq.com](https://console.groq.com/)
3. **AstraDB Account** — Create a free database at [astra.datastax.com](https://astra.datastax.com/)
   - You'll need: `Application Token`, `API Endpoint`, and a `Collection Name`

---

## 🚀 How to Run

### Step 1: Install Langflow

```bash
# Install Langflow via pip
pip install langflow

# Or using pipx (recommended)
pipx install langflow
```

### Step 2: Start Langflow

```bash
langflow run
```

This will start the Langflow server at `http://localhost:7860`

### Step 3: Import the Flow

1. Open Langflow in your browser at `http://localhost:7860`
2. Click **"Import"** or the upload icon
3. Select the file: **`500 test case generator.json`**
4. The full 3-stage pipeline will load in the canvas

### Step 4: Configure API Keys

Configure the following in each Groq component:

| Setting | Value |
|---|---|
| **Groq API Key** | Your Groq API key from [console.groq.com](https://console.groq.com/) |

Configure each AstraDB component:

| Setting | Value |
|---|---|
| **Application Token** | Your AstraDB application token |
| **API Endpoint** | Your AstraDB API endpoint URL |
| **Collection Name** | Name of your vector collection |

### Step 5: Run the Pipeline

1. **Stage 1 & 2:** Click the ▶️ play button on the **AstraDB** node to generate and store test cases
2. **Stage 3:** Open the **Playground** (chat icon) to interact with the RAG chatbot

### Example Chat Queries (Stage 3):

```
> "Give me only positive test cases for login functionality"
> "Show me edge cases for OTP"
> "List all negative test cases"
```

---

## 📁 Project Structure

```
500-test-case-generator/
│
├── 500 test case generator.json   # 🔧 Langflow flow (import this)
│
├── stage1-text-input.md           # 📝 Sample input for Stage 1
├── stage1-prompt-template.md      # 📋 Prompt template for Stage 1
├── stage1-groq.md                 # ⚙️  Groq constraints for Stage 1
│
├── stage2-generate-from-jira-text-input.md  # 📝 Sample Jira input for Stage 2
├── stage2-prompt-template.md      # 📋 Prompt template for Stage 2
│
├── stage3-playground-chat.md      # 💬 Sample chat interaction for Stage 3
├── stage3-prompt-template.md      # 📋 RAG prompt template for Stage 3
│
├── video1372419298.mp4            # 🎬 Demo video
└── README.md                      # 📖 This file
```

---

## 🎬 Demo

A demo video (`video1372419298.mp4`) is included in the repository showing the full pipeline in action — from input to test case generation to interactive RAG chat retrieval.

---

## 💡 Key Concepts

### Why 3 Stages?

```mermaid
graph TD
    S1["🟢 Stage 1<br/>Generate & Store"] --> S2["🔵 Stage 2<br/>Jira Ingest & Store"]
    S2 --> S3["🟣 Stage 3<br/>RAG Search & Chat"]

    S1 --- N1["Learn: Basic LLM + Prompt"]
    S2 --- N2["Learn: Guardrails + Vector DB"]
    S3 --- N3["Learn: RAG + Chat Interface"]

    style S1 fill:#166534,stroke:#4ade80,color:#fff
    style S2 fill:#1e40af,stroke:#60a5fa,color:#fff
    style S3 fill:#6b21a8,stroke:#c084fc,color:#fff
    style N1 fill:#0a0a0a,stroke:#333,color:#aaa
    style N2 fill:#0a0a0a,stroke:#333,color:#aaa
    style N3 fill:#0a0a0a,stroke:#333,color:#aaa
```

| Stage | What You Learn |
|---|---|
| **Stage 1** | Basic LLM prompting + structured output |
| **Stage 2** | Input guardrails, word limits, vector storage |
| **Stage 3** | RAG retrieval, type-filtered responses, chat UI |

### RAG (Retrieval-Augmented Generation)

Instead of relying solely on the LLM's training data, **Stage 3** uses RAG to:
- **Store** test cases as vector embeddings in AstraDB
- **Search** for relevant test cases using semantic similarity
- **Ground** the LLM's response in actual stored data (no hallucinations)

---

<div align="center">

**Built with ❤️ using Langflow, Groq & AstraDB**

</div>
]]>
