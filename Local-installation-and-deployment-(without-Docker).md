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
pip install -r jobs/calculate_embeddings/requirements.txt
python -m nltk.downloader punkt_tab
```

For R, you need to first install R and then run in a terminal:

```sh
Rscript -e 'install.packages("renv")'
Rscript -e 'renv::restore("jobs/calculate_embeddings")
```

#### Run job

Once the job has ran successfully, you should see the following files in your working directory:

- `analysis_df.csv`: Preprocessed text from documentation files (~10 MB)
- `corpus_embeddings.pth`: Binary file containing vector embeddings (~1 MB)

### 2. Run "Fetch universe metadata" job

#### Install requirements

#### Run job

### 3. Launch the FastAPI app

#### Install requirements

#### Copy inputs

#### Launch app
