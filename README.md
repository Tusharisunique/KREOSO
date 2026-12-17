# KREOSO

**Self-Evolving Enterprise Knowledge Brain** - A modular Java & Spring Boot RAG platform combining local Ollama inference, `pgvector` HNSW semantic search, confidence-scored reasoning, and human-in-the-loop feedback capture.

[![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)](https://openjdk.org/projects/jdk/17/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.0-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector%20HNSW-4169E1?logo=postgresql&logoColor=white)](https://github.com/pgvector/pgvector)
[![Ollama](https://img.shields.io/badge/Ollama-llama3.1%3A8b%20%7C%20nomic--embed--text-000000?logo=ollama&logoColor=white)](https://ollama.com/)
[![Maven](https://img.shields.io/badge/Build-Maven-C71A36?logo=apachemaven&logoColor=white)](https://maven.apache.org/)

[Overview](#overview) · [System Architecture](#system-architecture) · [Core Modules](#core-modules) · [Tech Stack](#tech-stack) · [Repository Structure](#repository-structure) · [Quick Start](#quick-start) · [Roadmap](#roadmap)

---

## Overview

Static enterprise search and naive RAG pipelines lose reliability when source documents drift, answers lack confidence transparency, and user corrections go unrecorded. **KREOSO** (internally `com.seekb`) addresses this with five decoupled Spring Boot microservices backed by PostgreSQL (`pgvector`) and local Ollama models. Documents are parsed, chunked, and indexed asynchronously, queried via cosine similarity with calibrated JSON confidence scores, and paired with persistent user feedback to drive continuous knowledge refinement.

![KREOSO Knowledge Brain](assets/demo.png)
*Minimalist high-contrast Thymeleaf interface (`Frontend`) showing document management, confidence-badged RAG responses, source attribution, and inline feedback controls.*

---

## System Architecture

```mermaid
flowchart LR
    A[Raw Enterprise Data<br/>PDF · DOCX · TXT] --> B[Ingestion_Layer :8081<br/>Parse & Chunk 750/50]
    B -->|Status: PENDING| C[(Knowledge_Graph<br/>PostgreSQL + pgvector)]
    C -->|Poll every 5s| D[Embedding_Layer :8082<br/>nomic-embed-text · 4 Threads]
    D -->|float 768 + HNSW Index<br/>Status: COMPLETED| C
    E[Frontend :8080<br/>Thymeleaf UI & Gateway] -->|POST /query/ask| F[Query_Reasoning_Layer :8083<br/>Cosine Top-5 + llama3.1:8b]
    C <-->|Vector Search <=>| F
    F -->|Answer + Confidence + Sources| E
    E -->|Thumbs Up/Down| G[Feedback_Layer :8084<br/>POST /feedback/save]
    G -->|Persist rating & ai_confidence| C
    C -.->|Evolution Foundation:<br/>Chunk Confidence & Re-ranking| D
```

### How the Self-Evolution Loop Works

1. **Confidence-Scored Reasoning:** `Query_Reasoning_Layer` forces `llama3.1:8b` into JSON mode (`"format": "json"`) to emit both an `answer` and an `ai_confidence` score (`0–100`).
2. **Low-Confidence Detection:** `Frontend` (`chat.html`) inspects the returned score and raises a `LOW CONFIDENCE ALERT` banner whenever confidence drops below `70%`.
3. **Human Signal Capture:** Users rate every response with `👍` (`1`) or `👎` (`-1`), which `GatewayController` forwards to `Feedback_Layer` (`POST /feedback/save`).
4. **Closed-Loop Persistence:** `FeedbackController` stores `query`, `answer`, `rating`, and `ai_confidence` in the `feedbacks` table alongside `chunks.confidence` (`DOUBLE PRECISION DEFAULT 1.0`), establishing the state required for automated chunk re-weighting, stale-fact pruning, and embedding updates.

---

## Core Modules

- **`Ingestion_Layer/` (Port `8081`)** — `IngestionController` (`POST /ingest`, `GET /ingest/all`, `DELETE /ingest/{name}`) accepts uploads up to `50MB`. `ParserFactory` selects `PDFParser` (Apache PDFBox `3.0.1`), `DOCXParser` (Apache POI `5.2.5`), or `TextParser` via `AbstractDocumentParser`. `ChunkingService` splits text into `750`-character windows with `50`-character overlap and persists `Chunk` entities to PostgreSQL with `status = "PENDING"` and `confidence = 1.0`.

- **`Embedding_Layer/` (Port `8082`)** — `EmbeddingApplication` (`@EnableScheduling`) triggers `EmbeddingService.scheduledEmbed()` every `5000ms` to fetch `PENDING` chunks. A 4-thread `ExecutorService` dispatches `EmbeddingWorker` tasks to `OllamaClient`, which calls Ollama's `/api/embeddings` endpoint with `nomic-embed-text`, stores `float[768]` vectors, and updates chunk status to `COMPLETED`.

- **`Knowledge_Graph/` (Persistence Schema)** — `schema.sql` provisions the `pgvector` extension (`CREATE EXTENSION IF NOT EXISTS vector;`) and defines the `chunks` and `feedbacks` tables in PostgreSQL/Supabase. Vector retrieval is accelerated by an HNSW cosine index (`USING hnsw (embedding vector_cosine_ops) WITH (m = 16, ef_construction = 64)`), structured to support future graph/entity extensions.

- **`Query_Reasoning_Layer/` (Port `8083`)** — `QueryController` exposes `GET /query/search` and `POST /query/ask`. `SearchService` embeds the query with `nomic-embed-text`, executes native `JdbcTemplate` cosine-distance retrieval (`ORDER BY embedding <=> CAST(? AS vector) LIMIT 5`) over `COMPLETED` chunks, intercepts simple greetings, and prompts `llama3.1:8b` via `/api/generate` (`stream: false`, `format: "json"`) to return `answer`, `sources`, and `confidence`.

- **`Feedback_Layer/` (Port `8084`)** — `FeedbackController` exposes `POST /feedback/save`, mapping `query`, `answer`, `rating` (`1` or `-1`), and `confidence` to the `Feedback` JPA entity and persisting records to the `feedbacks` table via `FeedbackRepository`.

- **`Frontend/` (Port `8080`)** — `GatewayApplication` and `GatewayController` act as the session-backed Thymeleaf web gateway routing requests to ports `8081–8084`. Includes `login.html` (`ADMIN` and `USER` roles), `admin.html` (document ingestion and deletion), `chat.html` (interactive Q&A, confidence badges, source citations, and feedback buttons), and a monochrome stylesheet (`style.css`).

---

## Tech Stack

| Layer | Technologies | Architectural Role |
| :--- | :--- | :--- |
| **Ingestion_Layer** | Java 17, Spring Boot 3.2.0 (Web, Data JPA), Apache PDFBox 3.0.1, Apache POI 5.2.5, Gson 2.10.1 | Multipart document upload, polymorphic PDF/DOCX/TXT extraction, overlapping chunking (`750`/`50`) |
| **Embedding_Layer** | Java 17, Spring Boot 3.2.0 (`@EnableScheduling`), `ExecutorService` (4 threads), Ollama (`nomic-embed-text`), Gson | Asynchronous background polling (`5s`) and 768-dim vector generation |
| **Knowledge_Graph** | PostgreSQL (Supabase), `pgvector`, HNSW Index (`m=16`, `ef_construction=64`) | Persistent chunk, embedding (`vector(768)`), confidence, and feedback storage |
| **Query_Reasoning_Layer** | Java 17, Spring Boot 3.2.0, `JdbcTemplate`, Ollama (`nomic-embed-text`, `llama3.1:8b`), Gson | Cosine similarity retrieval (Top-5) and JSON-enforced LLM answer synthesis |
| **Feedback_Layer** | Java 17, Spring Boot 3.2.0 (Web, Data JPA), PostgreSQL Driver | Captures human ratings (`1`/`-1`) and model confidence scores into `feedbacks` |
| **Frontend** | Java 17, Spring Boot 3.2.0, Thymeleaf, `RestTemplate`, Vanilla JS, CSS | Session-based UI gateway (`/admin`, `/chat`), confidence alerts, and feedback triggers |
| **Orchestration** | Bash (`run_all.sh`), Maven, `lsof`, `curl` | Port cleanup (`8080–8084`), Ollama health check, and parallel service startup |

---

## Repository Structure

```text
KREOSO/
├── run_all.sh                                      # Cleans ports 8080-8084, checks Ollama, launches all 5 services
├── Knowledge_Graph/
│   └── schema.sql                                  # pgvector extension, chunks & feedbacks tables, HNSW index
├── Ingestion_Layer/                                # Port 8081 — Document parsing & chunking service
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/seekb/ingestion/
│       │   ├── IngestionApplication.java
│       │   ├── controller/IngestionController.java # POST /ingest, GET /ingest/all, DELETE /ingest/{name}
│       │   ├── model/Chunk.java
│       │   ├── parser/                             # ParserFactory, AbstractDocumentParser, PDF/DOCX/TextParser
│       │   ├── repository/ChunkRepository.java
│       │   └── service/                            # ChunkingService (750/50), IngestionService
│       └── resources/application.properties
├── Embedding_Layer/                                # Port 8082 — Scheduled background vectorizer
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/seekb/embedding/
│       │   ├── EmbeddingApplication.java           # @EnableScheduling entry point
│       │   ├── client/OllamaClient.java            # Calls /api/embeddings (nomic-embed-text)
│       │   ├── model/Chunk.java
│       │   ├── repository/ChunkRepository.java
│       │   ├── service/EmbeddingService.java       # 5s scheduler + 4-thread ExecutorService
│       │   └── worker/EmbeddingWorker.java
│       └── resources/application.properties
├── Query_Reasoning_Layer/                          # Port 8083 — Vector search & LLM reasoning
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/seekb/embedding/
│       │   ├── EmbeddingApplication.java
│       │   ├── client/OllamaClient.java            # Embeds queries & calls llama3.1:8b in JSON mode
│       │   ├── controller/QueryController.java     # GET /query/search, POST /query/ask
│       │   ├── model/Chunk.java
│       │   ├── repository/ChunkRepository.java
│       │   └── service/SearchService.java          # pgvector cosine search + RAG synthesis
│       └── resources/application.properties
├── Feedback_Layer/                                 # Port 8084 — Rating & confidence persistence
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/seekb/feedback/
│       │   ├── FeedbackApplication.java
│       │   ├── controller/FeedbackController.java  # POST /feedback/save
│       │   ├── model/Feedback.java
│       │   └── repository/FeedbackRepository.java
│       └── resources/application.properties
└── Frontend/                                       # Port 8080 — Thymeleaf UI & API Gateway
    ├── pom.xml
    └── src/main/
        ├── java/com/seekb/ui/
        │   ├── GatewayApplication.java
        │   └── controller/GatewayController.java   # Auth, /admin/*, /chat/* routing
        └── resources/
            ├── application.properties
            ├── static/css/style.css
            └── templates/                          # login.html, admin.html, chat.html
```

---

## Quick Start

### Prerequisites

- **Java 17+** and **Apache Maven 3.8+**
- **PostgreSQL 15+** (or **Supabase**) with the `pgvector` extension enabled
- **Ollama** running locally on `http://localhost:11434`
- **Unix utilities:** `bash`, `lsof`, and `curl` (required by `run_all.sh`)

### 1. Clone the Repository

```bash
git clone https://github.com/Tusharisunique/KREOSO.git
cd KREOSO
```

### 2. Initialize the Database

Execute `Knowledge_Graph/schema.sql` against your PostgreSQL or Supabase database to enable `pgvector`, create `chunks` and `feedbacks`, and build the HNSW index:

```bash
psql "<YOUR_POSTGRES_CONNECTION_STRING>" -f Knowledge_Graph/schema.sql
```

### 3. Configure Service Properties

Update `spring.datasource.url`, `spring.datasource.username`, and `spring.datasource.password` (and `ollama.base-url` if remote) in each backend service's `application.properties`:

- `Ingestion_Layer/src/main/resources/application.properties` (Port `8081`)
- `Embedding_Layer/src/main/resources/application.properties` (Port `8082`)
- `Query_Reasoning_Layer/src/main/resources/application.properties` (Port `8083`)
- `Feedback_Layer/src/main/resources/application.properties` (Port `8084`)

### 4. Pull Required Ollama Models

```bash
ollama serve
ollama pull nomic-embed-text
ollama pull llama3.1:8b
```

### 5. Launch All Microservices

```bash
chmod +x run_all.sh
./run_all.sh
```

Open the application at **`http://localhost:8080`** and sign in using the `admin` or `user` role defined in `GatewayController.java`.

*(To run a single service independently, execute `mvn spring-boot:run` inside its directory.)*

---

## Example Workflow & Roadmap

### End-to-End Usage Flow

1. **Ingest Knowledge (`Admin`):** Log in as `admin` at `http://localhost:8080`, upload a `.pdf`, `.docx`, or `.txt` file on `/admin`. `Ingestion_Layer` extracts text, splits it into `750`-char chunks (`50`-char overlap), and inserts `PENDING` rows into `chunks`.
2. **Background Vectorization:** Within `5` seconds, `Embedding_Layer` picks up `PENDING` chunks across `4` worker threads, generates `768`-dim embeddings via `nomic-embed-text`, and marks them `COMPLETED`.
3. **Query & Reasoning (`User`):** Log in as `user` to access `/chat` and submit a natural-language question. `Query_Reasoning_Layer` retrieves the top `5` matching chunks via `pgvector` cosine similarity and synthesizes a JSON response with `llama3.1:8b`, returning the answer, source filenames, and confidence percentage.
4. **Feedback Capture:** Click `👍` or `👎` beneath the answer. `Frontend` dispatches the rating and `ai_confidence` to `Feedback_Layer` (`POST /feedback/save`), recording the interaction in `feedbacks`.

### Roadmap

- [ ] **Automated Confidence Calibration Worker:** Consume `feedbacks` ratings in a scheduled job to dynamically reinforce or decay `chunks.confidence` and prune stale segments.
- [ ] **Entity & Relationship Knowledge Graph:** Extend `Knowledge_Graph/` with entity/edge extraction and multi-hop relational traversal alongside `pgvector` similarity search.
- [ ] **Externalized Configuration:** Move database credentials out of `application.properties` into environment variables (`.env`) and Docker Compose profiles.
- [ ] **Production Authentication:** Replace session role checks in `GatewayController` with Spring Security and hashed credentials.
- [ ] **Automated Test Suite:** Add unit and integration tests across `Ingestion_Layer`, `Embedding_Layer`, `Query_Reasoning_Layer`, and `Feedback_Layer`.
