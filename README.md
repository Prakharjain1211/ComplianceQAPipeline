# Brand Guardian AI — Video Compliance QA Pipeline

An automated, multimodal **Video Compliance Auditing** system built with **LangGraph**, **FastAPI**, **Azure AI Video Indexer**, **Azure AI Search**, and **Azure OpenAI (`gpt-4o`)**.

Given a YouTube video URL, Brand Guardian AI downloads the video, extracts both spoken dialogue (**speech-to-text transcript**) and on-screen text (**OCR**), retrieves the most relevant regulatory and brand-guideline clauses via **RAG**, and produces a structured compliance verdict (`PASS` / `FAIL`) with categorized violations.

---

## Table of Contents

- [Key Capabilities](#key-capabilities)
- [Architecture](#architecture)
- [Workflow & State Schema](#workflow--state-schema)
- [Observability & Telemetry](#observability--telemetry)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Setup & Configuration](#setup--configuration)
- [Usage](#usage)
  - [1. Index Compliance Documents](#1-index-compliance-documents)
  - [2. Run the CLI Audit Simulation](#2-run-the-cli-audit-simulation)
  - [3. Run the FastAPI Server](#3-run-the-fastapi-server)
- [API Reference](#api-reference)
- [Troubleshooting](#troubleshooting)

---

## Key Capabilities

- **Multimodal Video Ingestion**: Captures both audio transcripts and visual on-screen text (OCR) via **Azure AI Video Indexer**.
- **Retrieval-Augmented Compliance Auditing (RAG)**: Grounds every audit in your official PDFs stored in **Azure AI Search** (`brand-compliance-rules`).
- **Deterministic Structured Verdicts**: Uses **Azure OpenAI (`gpt-4o`, `temperature=0.0`)** to return strict JSON compliance findings (`category`, `severity`, `description`, `status`, `final_report`).
- **Dual Execution Modes**: Run quick local audits via the CLI (`main.py`) or expose a production-ready REST API (`backend/src/api/server.py`) with interactive Swagger docs.
- **End-to-End Observability**: Ships with **Azure Monitor (OpenTelemetry)** instrumentation (`backend/src/api/telemetry.py`) and **LangSmith** tracing.

---

## Architecture

### System Pipeline

```mermaid
flowchart TD
    Input([YouTube Video URL]) --> Indexer

    subgraph LangGraph["LangGraph StateGraph (backend/src/graph/workflow.py)"]
        direction TB
        Indexer["Node 1: index_video_node"] --> Auditor["Node 2: audit_content_node"]
    end

    subgraph Ingestion["Video Ingestion & Indexing"]
        YTDLP["yt-dlp + ffmpeg\n(temp_audit_video.mp4)"]
        AzureVI["Azure AI Video Indexer\n(Transcript + OCR + Metadata)"]
        YTDLP -->|Upload & Cleanup| AzureVI
    end

    subgraph KnowledgeBase["RAG Knowledge Base"]
        PDFs[("Compliance PDFs\nbackend/data/")] -->|index_documents.py| Search[("Azure AI Search\nbrand-compliance-rules")]
    end

    subgraph Reasoning["LLM Compliance Reasoning"]
        Embed["Azure OpenAI\ntext-embedding-3-small"]
        GPT4o["Azure OpenAI\ngpt-4o (temp=0.0)"]
    end

    Indexer <--> Ingestion
    Auditor -->|Query: Transcript + OCR| Embed
    Embed --> Search
    Search -->|Top-3 Matching Rules| Auditor
    Auditor <--> GPT4o
    Auditor --> Output([Audit Report: PASS / FAIL])
```

### API Request Lifecycle

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant FastAPI as FastAPI (/audit)
    participant OTel as Azure Monitor / LangSmith
    participant Indexer as Node: indexer
    participant VI as Azure Video Indexer
    participant Search as Azure AI Search
    participant LLM as Azure OpenAI (gpt-4o)

    Client->>FastAPI: POST /audit { "video_url": "..." }
    FastAPI->>OTel: Auto-instrument request trace
    FastAPI->>Indexer: invoke(initial_inputs)
    Indexer->>Indexer: Download & merge MP4 (yt-dlp + ffmpeg)
    Indexer->>VI: Acquire ARM + VI tokens (DefaultAzureCredential)
    Indexer->>VI: Upload local MP4 & delete temp file
    loop Every 30s until Processed
        Indexer->>VI: Poll /Index status
    end
    VI-->>Indexer: Transcript, OCR text, Duration
    Indexer->>Search: Embed (text-embedding-3-small) & similarity_search(k=3)
    Search-->>LLM: Top-3 regulatory rules + Transcript + OCR
    LLM-->>FastAPI: Structured JSON (status, compliance_results, final_report)
    FastAPI-->>Client: 200 OK AuditResponse
```

---

## Workflow & State Schema

The LangGraph `StateGraph` (`backend/src/graph/workflow.py`) executes `[START] -> indexer -> auditor -> [END]` over a shared `VideoAuditState` (`backend/src/graph/state.py`):

| Field | Type | Populated By | Description |
| :--- | :--- | :--- | :--- |
| `video_url` | `str` | Caller | Source YouTube URL (`youtube.com` / `youtu.be`). |
| `video_id` | `str` | Caller | Short tracking ID (e.g., `vid_82656c29`). |
| `local_file_path` | `Optional[str]` | `indexer` | Temporary local video path during ingestion. |
| `video_metadata` | `Dict[str, Any]` | `indexer` | Extracted duration (seconds) and platform metadata. |
| `transcript` | `Optional[str]` | `indexer` | Full concatenated speech-to-text transcript. |
| `ocr_text` | `List[str]` | `indexer` | On-screen text strings detected by Video Indexer. |
| `compliance_results` | `List[ComplianceIssue]` | `auditor` | Append-only list of violations (`category`, `severity`, `description`, optional `timestamp`). |
| `final_status` | `str` | `auditor` / `indexer` | `"PASS"` or `"FAIL"`. |
| `final_report` | `str` | `auditor` | Natural-language executive summary of audit findings. |
| `errors` | `List[str]` | Any node | Append-only list of system/processing errors. |

### Node Behavior
1. **`index_video_node` (`backend/src/graph/nodes.py`)**:
   - Validates that `video_url` is a YouTube link and downloads `temp_audit_video.mp4` via `yt-dlp`.
   - Authenticates to Azure Management (`https://management.azure.com/.default`) using `DefaultAzureCredential` and exchanges the ARM token for a Video Indexer Account token (`Contributor` scope).
   - Uploads the MP4 to Azure Video Indexer, removes the local `temp_audit_video.mp4` file, and polls every 30 seconds until the job reaches `Processed` (raising on `Failed` or `Quarantined`).
   - Extracts `transcript`, `ocr_text`, and `video_metadata`.
2. **`audit_content_node` (`backend/src/graph/nodes.py`)**:
   - Short-circuits with `Status: FAIL` (`"Audit skipped because video processing failed (No Transcript)."`) if `transcript` is empty.
   - Combines `transcript` and `ocr_text` to run a `similarity_search(..., k=3)` against Azure AI Search.
   - Sends the retrieved rules, metadata, transcript, and OCR text to `gpt-4o` (`temperature=0.0`), strips any Markdown code fences around JSON, and returns the parsed audit verdict.

---

## Observability & Telemetry

- **Azure Monitor OpenTelemetry (`backend/src/api/telemetry.py`)**:
  - `setup_telemetry()` runs at FastAPI startup (after `load_dotenv(override=True)` and before creating the `FastAPI` app).
  - When `APPLICATIONINSIGHTS_CONNECTION_STRING` is set, `configure_azure_monitor()` automatically instruments FastAPI endpoints, outbound HTTP/Azure Search dependency calls, and logs. If unset, telemetry gracefully disables itself without crashing the server.
- **LangSmith**:
  - Controlled via `LANGCHAIN_TRACING_V2`, `LANGCHAIN_ENDPOINT`, `LANGCHAIN_API_KEY`, and `LANGCHAIN_PROJECT` in `.env` for step-by-step LangGraph and LLM trace inspection.

---

## Project Structure

```text
ComplianceQAPipeline/
├── main.py                              # CLI simulation entry point (generates session ID, runs graph, prints report)
├── pyproject.toml                       # Project metadata and dependencies (Python >= 3.14)
├── uv.lock                              # Locked dependency versions
├── .gitignore                           # Excludes .venv, .env, *.mp4, and Python cache/build artifacts
└── backend/
    ├── data/                            # Source regulatory & platform compliance PDFs
    │   ├── 1001a-influencer-guide-508_1.pdf
    │   └── youtube-ad-specs.pdf
    ├── scripts/
    │   └── index_documents.py           # Loads PDFs (PyPDFLoader), chunks text, and indexes vectors in Azure AI Search
    └── src/
        ├── api/
        │   ├── server.py                # FastAPI application (POST /audit, GET /health, Swagger /docs)
        │   └── telemetry.py             # Azure Monitor OpenTelemetry initialization
        ├── graph/
        │   ├── state.py                 # VideoAuditState and ComplianceIssue TypedDict schemas
        │   ├── nodes.py                 # index_video_node and audit_content_node implementations
        │   └── workflow.py              # Compiles the LangGraph StateGraph into `app`
        └── services/
            └── video_indexer.py         # VideoIndexerService (yt-dlp download, ARM/VI auth, upload, polling, extraction)
```

---

## Prerequisites

- **Python** `>= 3.14` and [`uv`](https://docs.astral.sh/uv/)
- **`ffmpeg`** installed and on `PATH` (required by `yt-dlp` to mux separate YouTube video and audio streams into `.mp4`)
- **Azure CLI** (`az`) for local `DefaultAzureCredential` authentication
- **Provisioned Azure Resources**:
  - **Azure Video Indexer** account
  - **Azure AI Foundry / Azure OpenAI** resource with `gpt-4o` and `text-embedding-3-small` deployments
  - **Azure AI Search** service
  - **Azure Application Insights** *(optional)*

---

## Setup & Configuration

1. **Install dependencies:**
   ```bash
   uv sync
   ```

2. **Authenticate with Azure CLI:**
   ```bash
   az login
   ```
   *(If your tenant enforces MFA (`AADSTS50076`), target your tenant explicitly: `az login --tenant <TENANT_ID>`.)*

3. **Create a `.env` file in the repository root:**

   | Variable | Required | Description |
   | :--- | :---: | :--- |
   | `AZURE_OPENAI_API_KEY` | Yes | API key for Azure AI Foundry / Azure OpenAI. |
   | `AZURE_OPENAI_ENDPOINT` | Yes | Base resource URL (e.g. `https://<resource>.services.ai.azure.com`, **without** `/openai/v1`). |
   | `AZURE_OPENAI_API_VERSION` | Yes | API version (e.g. `2024-02-01`). |
   | `AZURE_OPENAI_CHAT_DEPLOYMENT` | Yes | Chat deployment name (`gpt-4o`). |
   | `AZURE_OPENAI_EMBEDDING_DEPLOYMENT` | Yes | Embedding deployment name (`text-embedding-3-small`). |
   | `AZURE_SEARCH_ENDPOINT` | Yes | Azure AI Search endpoint (`https://<service>.search.windows.net`). |
   | `AZURE_SEARCH_API_KEY` | Yes | Azure AI Search admin/query key. |
   | `AZURE_SEARCH_INDEX_NAME` | Yes | Target search index name (`brand-compliance-rules`). |
   | `AZURE_VI_NAME` | Yes | Azure Video Indexer resource name. |
   | `AZURE_VI_LOCATION` | Yes | Azure region (e.g. `eastus`). |
   | `AZURE_VI_ACCOUNT_ID` | Yes | Video Indexer Account GUID. |
   | `AZURE_SUBSCRIPTION_ID` | Yes | Azure Subscription ID containing Video Indexer. |
   | `AZURE_RESOURCE_GROUP` | Yes | Resource Group containing Video Indexer. |
   | `APPLICATIONINSIGHTS_CONNECTION_STRING` | No | Azure Monitor / App Insights connection string. |
   | `LANGCHAIN_TRACING_V2` | No | Set to `true` to enable LangSmith tracing. |
   | `LANGCHAIN_ENDPOINT` | No | `https://api.smith.langchain.com` |
   | `LANGCHAIN_API_KEY` | No | LangSmith API key. |
   | `LANGCHAIN_PROJECT` | No | LangSmith project name (e.g. `brand-guardian-prod`). |

---

## Usage

### 1. Index Compliance Documents
Populate the Azure AI Search index with the regulatory PDFs in `backend/data/`:
```bash
uv run python backend/scripts/index_documents.py
```

### 2. Run the CLI Audit Simulation
Run an audit against the sample YouTube URL configured in `main.py`:
```bash
uv run python main.py
```

### 3. Run the FastAPI Server
Start the development server with auto-reload:
```bash
uv run uvicorn backend.src.api.server:app --reload
```
- **Swagger UI:** `http://localhost:8000/docs`
- **OpenAPI JSON:** `http://localhost:8000/openapi.json`

---

## API Reference

### `GET /health`
Verifies that the service is running.
```json
{
  "status": "healthy",
  "service": "Brand Guardian AI"
}
```

### `POST /audit`
Runs the full `Indexer -> Auditor` LangGraph pipeline for a YouTube video.

**Request:**
```bash
curl -X POST http://localhost:8000/audit \
  -H "Content-Type: application/json" \
  -d '{"video_url": "https://www.youtube.com/watch?v=dT7S75eYhcQ"}'
```

**Response (`200 OK`):**
```json
{
  "session_id": "82656c29-258e-40c8-8b51-5046eafc6e25",
  "video_id": "vid_82656c29",
  "status": "FAIL",
  "final_report": "The video contains critical violations related to misleading claims about product invisibility, lack of endorsement transparency, and potential trademark misuse.",
  "compliance_results": [
    {
      "category": "Claim Validation",
      "severity": "CRITICAL",
      "description": "The claim 'Sunscreen you can't see' could be misleading..."
    }
  ]
}
```

---

## Troubleshooting

- **`yt-dlp`: `Requested format is not available` or `ffmpeg is not installed`**
  - Ensure `ffmpeg` is installed (`winget install Gyan.FFmpeg` on Windows) and restart your terminal so `PATH` updates take effect.
  - Avoid forcing `player_client: ['android', 'web']` in `VideoIndexerService.download_youtube_video`; use `yt-dlp`'s default client selection with `'format': 'bestvideo[ext=mp4]+bestaudio[ext=m4a]/best[ext=mp4]/best'` and `'merge_output_format': 'mp4'`.
- **`DefaultAzureCredential failed to retrieve a token`**
  - Verify `az login` has been completed in your environment, or configure `AZURE_TENANT_ID`, `AZURE_CLIENT_ID`, and `AZURE_CLIENT_SECRET` in `.env`.
  - If `az login` reports `AADSTS50076` (MFA required), run `az login --tenant <TENANT_ID>`.
- **Azure OpenAI `404 Resource Not Found` on embeddings/chat**
  - Ensure `AZURE_OPENAI_ENDPOINT` does **not** end with `/openai/v1` (LangChain appends `/openai/deployments/...` automatically) and that `AZURE_OPENAI_API_VERSION` is non-empty (e.g., `2024-02-01`).
