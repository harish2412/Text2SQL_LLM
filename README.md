# Text2SQL

Turns a plain English question into a SQL query, even when the user does not say which database it is about. The system first finds the right schema with retrieval, then a fine-tuned T5-base model writes the query.

## About the project

This was a two-person project for DS 5983 at Northeastern University, by Sabari Mathavan Balasubramanian and me. The write-up is in `DS5983.ProjectReport.pdf` and the slides are in `DS5983.Presentations.pdf`.

The goal was to let people query databases without knowing SQL. In a setting with many databases, that means solving two problems. The system has to pick the right schema, and it has to write a query that actually runs.

## How it works

```mermaid
flowchart LR
    Q[Question] --> E[Embed with bge-small]
    E --> F[FAISS search over schemas]
    F --> P[Prompt with question and schema]
    P --> T[Fine-tuned T5-base]
    T --> S[SQL query]
```

**Schema retrieval.** Each SQLite database's schema is turned into text, with tables, columns, types, and primary and foreign keys. The text is embedded with `BAAI/bge-small-en-v1.5` and stored in a FAISS index. At question time the closest schema is picked.

**SQL generation.** The question and the retrieved schema go into one prompt in the same format used for training. T5-base was fully fine-tuned on the Spider dataset for 5 epochs. It generates the query with beam search over 5 beams.

**Web app.** A Flask app lets you upload `.sqlite` files, view their schemas, ask questions, and delete databases. Each answer shows the generated SQL, the database that was picked, and the exact prompt sent to the model.

## Results

Test results on the Spider benchmark, from Table 2 in `DS5983.ProjectReport.pdf`.

| Metric | Score |
|---|---|
| Execution match accuracy | 44.96% |
| Exact match accuracy | 31.13% |

## Tech

- PyTorch and Hugging Face Transformers (T5-base)
- sentence-transformers and FAISS for schema retrieval
- Flask with plain HTML and JavaScript
- SQLite

## How to run

The fine-tuned weights are not in the repo. The app looks for `model/best_model.pt`. Without it, the app falls back to the untrained T5-base model, which will not produce useful SQL. To get the weights, run `NL2SQL.ipynb`, which trains the model and saves `best_model.pt`. Then copy that file to `model/best_model.pt`. Training needs the Spider dataset, which is not included here.

The repo has no requirements file. These are the packages the app imports.

```bash
pip install flask torch transformers sentencepiece sentence-transformers faiss-cpu numpy
```

Start the app from the repo root.

```bash
python run.py
```

Six example databases are already uploaded and indexed in `data/uploads/` and `data/vector_store/`.

## Project structure

```
app/
  routes.py               Flask routes for upload, schemas, questions, and delete
  services.py             Schema extraction, FAISS index, and SQL generation
static/index.html         Web UI
run.py                    Starts the Flask app
NL2SQL.ipynb              Fine-tuning and evaluation
rag-evaluation.ipynb      Schema retrieval evaluation
data/
  evaluation/             Spider test file, schemas, and test databases
  uploads/                Databases the app can query
  vector_store/           FAISS index and database IDs
DS5983.ProjectReport.pdf
DS5983.Presentations.pdf
```
