This is how to set up and deploy the Epiverse search backend on your local computer (or a virtual machine) without using Docker.

## Requirements

This was confirmed running with reasonable performance on a machine with:

- 16 Go of RAM
- 4 cores (8 threads) @ 1.30GHz

It may also run on less powerful machines but it needs to be tested and confirmed.

## Instructions

### 1. Run "Calculate embeddings" job

#### Install requirements

This job is primarily running in python but will also call a subprocess in R, so we need to install the relevant libraries/packages for both languages.

For python, run in a terminal:

```sh
pip install -r jobs/calculate-embeddings/requirements.txt
python -m nltk.downloader punkt_tab
```

For R, you need to first install R and then run in a terminal:

```sh
Rscript -e 'install.packages("renv")'
Rscript -e 'renv::restore("jobs/calculate-embeddings")
```

#### Run job

You can now run this job with the following command:

```sh
python jobs/calculate-embeddings/save_embeddings_locally.py
````

Once the job has run successfully, you should see the following files in your working directory:

- `analysis_df.csv`: Preprocessed text from documentation files (~10 MB)
- `corpus_embeddings.pth`: Binary file containing vector embeddings (~1 MB)

### 2. Run "Fetch universe metadata" job

This job only uses python base libraries and can run directly with the following command:

```sh
python jobs/fetch-universe-metadata/save_metadata_locally.py
````

Once the job has run successfully, you should see the following file in your working directory

- `epipkgs_metadata.json`: JSON file containing the tools' metadata that will be appended to the search results (< 100 KB)

### 3. Launch the FastAPI app

#### Install requirements

#### Copy inputs

You need to copy the 3 files created previously to the `data/` folder:

- `analysis_df.csv`
- `corpus_embeddings.pth`
- `epipkgs_metadata.json`

#### Launch app
