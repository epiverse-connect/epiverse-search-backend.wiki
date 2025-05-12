## Repository folders <-> Azure components mapping

```
├── api                                      # Azure App Service
├── data                                     # Azure Blob Storage (populated by the output of Azure Functions)
└── jobs
    ├── calculate-embeddings                 # Azure Function 1
    └── fetch-universe-metadata              # Azure Function 2
```

## Architecture diagram

## Requirements for each component

### Azure App Service

### Azure Blob Storage

- Files and sizes:
  - `analysis_df.csv`: Preprocessed text from documentation files (~10 MB)
  - `corpus_embeddings.pth`: Binary file containing vector embeddings (~1 MB)

- Access frequency:
  - Files are updated monthly from the Azure Functions described below
  - Files are read into memory each time the Azure App Service is retstarted

### Azure Function 1


### Azure Function 2

