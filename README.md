# Meeting 4, Module 3 — Starter Files

This directory contains the application files for the Docker exercise.

## Files provided

- `app.py`
- `requirements.txt`

Your task is to create:

- `Dockerfile`
- `.dockerignore`

## Goal

Build a Docker image for the application and run it locally.

## Requirements

Your Dockerfile should:

1. Use `python:3.11-slim` as the base image.
2. Set `/app` as the working directory.
3. Copy and install the Python dependencies.
4. Copy the application code.
5. Start the application with Python.

## Build

```bash
docker build -t docker-demo .
```

## Run

```bash
docker run --rm -p 8080:5000 docker-demo
```

Open:

- http://localhost:8080
- http://localhost:8080/health

## Optional local run without Docker

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```
