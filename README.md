# Text Summarizer using Hugging Face

End-to-end MLOps project for abstractive text summarization. The project trains a
Pegasus sequence-to-sequence model on the SAMSum dialogue summarization dataset,
evaluates it with ROUGE metrics, and exposes the trained model through a FastAPI
service.

## Features

- Data ingestion from a remote ZIP dataset.
- Data transformation with the `google/pegasus-cnn_dailymail` tokenizer.
- Model fine-tuning with Hugging Face Transformers.
- ROUGE evaluation saved to `artifacts/model_evaluation/metrics.csv`.
- FastAPI endpoints for training and prediction.
- Docker-ready API deployment.

## Project Structure

```text
.
├── app.py                         # FastAPI application
├── main.py                        # Full training pipeline entrypoint
├── config/config.yaml             # Dataset, model, and artifact paths
├── params.yaml                    # Training hyperparameters
├── src/textSummarizer
│   ├── components                 # Pipeline building blocks
│   ├── config                     # Configuration manager
│   ├── entity                     # Configuration data classes
│   ├── pipeline                   # Training and prediction pipelines
│   └── utils                      # Shared helpers
└── research                       # Experiment notebooks
```

Generated data, trained models, logs, and virtual environments are ignored by Git
through `.gitignore`.

## Prerequisites

- Python 3.10 recommended.
- `pip` and `venv`.
- A GPU is recommended for training, but the code can run on CPU for smaller
  experiments.

## Local Installation

Create and activate a virtual environment:

```bash
python -m venv venv
```

On Windows PowerShell:

```bash
.\venv\Scripts\Activate.ps1
```

On macOS/Linux:

```bash
source venv/bin/activate
```

Install the dependencies:

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

## Training Pipeline

Run the complete pipeline:

```bash
python main.py
```

The pipeline executes:

1. Data ingestion into `artifacts/data_ingestion`.
2. Dataset tokenization into `artifacts/data_transformation`.
3. Model training into `artifacts/model_trainer`.
4. Model evaluation into `artifacts/model_evaluation`.

You can tune training values in `params.yaml` and update dataset/model paths in
`config/config.yaml`.

## Run the API Locally

Start the FastAPI server:

```bash
uvicorn app:app --host 0.0.0.0 --port 8080
```

Open the interactive Swagger documentation:

```text
http://localhost:8080/docs
```

Available endpoints:

- `GET /` redirects to the API documentation.
- `GET /train` launches `python main.py`.
- `POST /predict?text=your_text_here` returns a generated summary.

Prediction requires a trained model and tokenizer under:

```text
artifacts/model_trainer/pegasus-samsum-model
artifacts/model_trainer/tokenizer
```

## Docker Deployment

Build the image:

```bash
docker build -t text-summarizer-api .
```

Run the container:

```bash
docker run -p 8080:8080 text-summarizer-api
```

Then visit:

```text
http://localhost:8080/docs
```

For production deployment, train the model first, provide the generated
`artifacts/model_trainer` directory to the runtime environment, and run the API
behind a process manager or container platform such as Docker, Kubernetes,
Render, Railway, or an AWS/GCP/Azure container service.

## GitHub Deployment Workflow

After creating a GitHub repository, push the project with:

```bash
git init
git add .
git commit -m "Initial text summarizer project"
git branch -M main
git remote add origin https://github.com/<username>/<repository>.git
git push -u origin main
```
