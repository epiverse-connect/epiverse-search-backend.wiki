This is how to set up and deploy the Epiverse search backend on your local computer (or a virtual machine) using Docker.

## Requirements

### Software

- Docker Engine
- Docker CLI
- Docker Compose

## Instructions

The various elements of this app (scheduled jobs updating the data, storage, REST API) are bundled via docker compose and the app can be started via:

```
docker compose up
```

at the root of this repository.