# Brand Guardian AI — Video Compliance QA Pipeline

An automated, multimodal **Video Compliance Auditing** pipeline built with **LangGraph**, **Azure AI Video Indexer**, **Azure AI Search**, **Azure OpenAI (`gpt-4o`)**, and **FastAPI**.

Given a YouTube video URL, the pipeline downloads and indexes the video's speech and on-screen text (OCR), retrieves relevant regulatory & brand compliance rules from a vector knowledge base, and generates a structured compliance audit report.

---

## Architecture

```mermaid
flowchart LR
    A[YouTube URL] --> B[Indexer Node]
    B -->|yt-dlp + ffmpeg| C[Local MP4]
    C -->|Azure Video Indexer| D[Transcript + OCR Text]
    D --> E[Auditor Node]
    F[(Compliance PDFs)] -->|index_documents.py| G[(Azure AI Search)]
    G -->|RAG Similarity Search| E
    E -->|Azure OpenAI GPT-4o| H[Compliance Audit Report]
```

### Workflow Graph (`LangGraph`)
Defined in `backend/src/graph/workflow.py`:
1. **`indexer` (`index_video_node`)**: Downloads the YouTube video via `yt-dlp`, uploads it to **Azure Video Indexer**, polls until processing completes, and extracts the full speech-to-text transcript and on-screen OCR text.
2. **`auditor` (`audit_content_node`)**: Embeds the transcript + OCR content using `text-embedding-3-small`, queries **Azure AI Search** (`brand-compliance-rules`) for matching regulatory rules, and invokes **Azure OpenAI (`gpt-4o`)** to return structured violations (`PASS` / `FAIL`) and a natural-language summary.

---

## Features

- **Multimodal Video Analysis**: Evaluates both spoken audio (transcript) and visual on-screen text (OCR).
- **RAG-Powered Rule Validation**: Grounds compliance checks in your own regulatory PDFs (`backend/data/`).
- **Structured Audit Output**: Classifies violations by `category`, `severity` (`CRITICAL`, `MAJOR`, `MODERATE`), and `description`.
- **CLI & REST API**: Run one-off audits via `main.py` or serve production requests via FastAPI (`/audit`, `/health`, `/docs`).
- **Full Observability**: Integrated **Azure Monitor (OpenTelemetry)** instrumentation and **LangSmith** tracing.

---

## Project Structure

```text
ComplianceQAPipeline/
├── main.py                              # CLI entry point for running an audit simulation
├── pyproject.toml                       # Project dependencies (managed with uv)
├── backend/
│   ├── data/                            # Source compliance & ad-spec PDFs
│   │   ├── 1001a-influencer-guide-508_1.pdf
│   │   └── youtube-ad-specs.pdf
│   ├── scripts/
│   │   └── index_documents.py           # Chunks PDFs & uploads embeddings to Azure AI Search
│   └── src/
│       ├── api/
│       │   ├── server.py                # FastAPI server (/audit, /health, /docs)
│       │   └── telemetry.py             # Azure Monitor OpenTelemetry setup
│       ├── graph/
│       │   ├── state.py                 # VideoAuditState & ComplianceIssue schemas
│       │   ├── nodes.py                 # Indexer & Auditor LangGraph nodes
│       │   └── workflow.py              # Compiled LangGraph StateGraph
│       └── services/
│           └── video_indexer.py         # YouTube download & Azure Video Indexer client
└── .gitignore
```

---

## Prerequisites

- **Python** `>= 3.14` and [`uv`](https://docs.astral.sh/uv/)
- **`ffmpeg`** installed and available on `PATH` (for merging YouTube video + audio streams via `yt-dlp`)
- **Azure CLI** (`az login`) or Service Principal credentials with access to **Azure Video Indexer**
- Provisioned Azure resources:
  - **Azure Video Indexer**
  - **Azure AI Foundry / Azure OpenAI** (`gpt-4o` & `text-embedding-3-small` deployments)
  - **Azure AI Search**
  - **Azure Application Insights** *(optional, for OpenTelemetry)*

---

## Setup & Configuration

1. **Install dependencies:**
   ```bash
   uv sync
   ```

2. **Sign in to Azure (for Video Indexer ARM/Account token auth):**
   ```bash
   az login
   ```

3. **Create a `.env` file in the project root:**
   ```env
   # --- AZURE OPENAI ---
   AZURE_OPENAI_API_KEY="<your-azure-openai-api-key>"
   AZURE_OPENAI_ENDPOINT="https://<your-resource>.services.ai.azure.com"
   AZURE_OPENAI_API_VERSION="2024-02-01"
   AZURE_OPENAI_CHAT_DEPLOYMENT="gpt-4o"
   AZURE_OPENAI_EMBEDDING_DEPLOYMENT="text-embedding-3-small"

   # --- AZURE AI SEARCH ---
   AZURE_SEARCH_ENDPOINT="https://<your-search-service>.search.windows.net"
   AZURE_SEARCH_API_KEY="<your-search-admin-key>"
   AZURE_SEARCH_INDEX_NAME="brand-compliance-rules"

   # --- AZURE VIDEO INDEXER ---
   AZURE_VI_NAME="<your-video-indexer-name>"
   AZURE_VI_LOCATION="eastus"
   AZURE_VI_ACCOUNT_ID="<your-vi-account-id>"
   AZURE_SUBSCRIPTION_ID="<your-subscription-id>"
   AZURE_RESOURCE_GROUP="<your-resource-group>"

   # --- OBSERVABILITY (Optional) ---
   APPLICATIONINSIGHTS_CONNECTION_STRING="<your-appinsights-connection-string>"
   LANGCHAIN_TRACING_V2=true
   LANGCHAIN_ENDPOINT="https://api.smith.langchain.com"
   LANGCHAIN_API_KEY="<your-langsmith-api-key>"
   LANGCHAIN_PROJECT="brand-guardian-prod"
   ```

---

## Usage

### 1. Index Compliance Documents (First-Time Setup)
Load the PDFs in `backend/data/` into your Azure AI Search index:
```bash
uv run python backend/scripts/index_documents.py
```

### 2. Run the CLI Simulation
Execute a sample audit against the configured YouTube URL in `main.py`:
```bash
uv run python main.py
```

### 3. Start the FastAPI Server
```bash
uv run uvicorn backend.src.api.server:app --reload
```
- **Interactive API Docs (Swagger UI):** `http://localhost:8000/docs`
- **Health Check:** `GET http://localhost:8000/health`
- **Run Audit:** `POST http://localhost:8000/audit`
  ```json
  {
    "video_url": "https://www.youtube.com/watch?v=dT7S75eYhcQ"
  }
  ```

#### Example Response
```json
{
  "session_id": "82656c29-258e-40c8-8b51-5046eafc6e25",
  "video_id": "vid_82656c29",
  "status": "FAIL",
  "final_report": "The video contains critical violations related to misleading claims...",
  "compliance_results": [
    {
      "category": "Claim Validation",
      "severity": "CRITICAL",
      "description": "Explanation of the detected violation..."
    }
  ]
}
```
