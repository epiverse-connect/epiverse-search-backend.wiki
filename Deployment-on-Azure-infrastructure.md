## Repository folders <-> Azure components mapping

```
├── app                                      # Azure App Service
├── data                                     # Azure Blob Storage (populated by the output of Azure Functions)
└── jobs
    ├── calculate-embeddings                 # Azure Function 1
    └── fetch-universe-metadata              # Azure Function 2
```

## Architecture diagram


## Requirements for each component

### Azure App Service

- **Purpose**: Hosts the FastAPI backend to serve HTTP search queries.
- **Runtime**: Python 3.10 (or higher, compatible with FastAPI + PyTorch)
- **Memory/CPU**:
- **Startup behavior**:
  - Loads `corpus_embeddings.pth`, `analysis_df.csv`, and `metadata.json` from Azure Blob Storage into memory at boot

---

### Azure Blob Storage

- **Purpose**: Stores all the intermediate and final data outputs used by the search engine.
- **Access pattern**:
  - Write: By Azure Functions (monthly)
  - Read: By App Service at startup
- **Files and sizes**:
  - `analysis_df.csv`: Preprocessed text from documentation files (~10 MB)
  - `corpus_embeddings.pth`: Binary file containing vector embeddings (~1 MB)
  - `metadata.json`: Metadata about each tool (~150 KB)

---

### Azure Function 1 – `calculate-embeddings`

- **Source**: `jobs/calculate-embeddings`
- **Trigger**: Timer (monthly CRON schedule)
- **Memory/CPU requirements**:
  - Recommended: 1 vCPU (no async work) / 4 GB RAM
- **Duration**: Expected runtime under 5–10 minutes
- **Stateless**: Yes

---

### Azure Function 2 – `fetch-universe-metadata`

- **Source**: `jobs/fetch-universe-metadata`
- **Trigger**: Timer (monthly CRON schedule)
- **Memory/CPU requirements**:
  - Very lightweight: the smallest possible instance should be sufficient.
- **Duration**: Expected runtime under 1 minute
- **Stateless**: Yes
