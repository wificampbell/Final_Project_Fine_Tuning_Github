# Beauty Product Review Analysis: Fine-Tuning and RAG

## Project Overview

This project investigates whether fine-tuning and Retrieval-Augmented Generation (RAG) improve a language model's ability to answer questions about Amazon Beauty product reviews while maintaining general-purpose capabilities.

The base model used is **Qwen/Qwen2.5-0.5B-Instruct**. The project compares the base model, fine-tuned models, and a RAG system.

## Repository Contents

- `01_Fine_Tuning_Student.ipynb` – Notebook for preparing datasets, fine-tuning models, and evaluating results.
- `02_RAG_Student.ipynb` – Notebook for implementing and evaluating the RAG system.
- `project_utils.py` – Shared utility functions.
- `data/amazon_beauty_reviews.csv` – Original Amazon Beauty review dataset.
- `prepared/DatabaseA.json` – Original fine-tuning dataset.
- `prepared/DatasetB.json` – Modified fine-tuning dataset.
- `prepared/sft_A_train.jsonl` and `prepared/sft_A_validation.jsonl` – Dataset A training and validation files.
- `prepared/sft_B_train.jsonl` and `prepared/sft_B_validation.jsonl` – Dataset B training and validation files.
- `outputs/evaluation_benchmark.csv` – Shared evaluation benchmark containing 200 test cases.
- `outputs/sft_A_loss.csv` – Fine-tuning A training loss history.
- `outputs/sft_B_loss.csv` – Fine-tuning B training loss history.
- `models/genai_full_sft_A/` – Fine-tuned Dataset A model directory.
- `models/genai_full_sft_B/` – Fine-tuned Dataset B model directory.

*Note: Some generated files and model checkpoints may be stored in Google Drive rather than directly in this repository.*

## Requirements and Setup

The experiments were developed using Google Colab with a GPU runtime.

Required libraries include:

- Python
- PyTorch
- Transformers
- Datasets
- PEFT
- Accelerate
- Pandas
- NumPy
- Scikit-learn
- Sentence Transformers (for embedding-based RAG experiments)

Install the required packages in Google Colab or your Python environment:

```bash
pip install torch transformers datasets peft accelerate pandas numpy scikit-learn sentence-transformers
```

The notebooks use Google Drive to access datasets, prepared files, and saved model checkpoints.

To use Google Drive in Colab, run the Drive mounting cell when prompted and ensure the project directory is accessible.

## Running the Notebooks

### 1. Fine-Tuning Notebook

Open `01_Fine_Tuning_Student.ipynb`.

This notebook performs the following tasks:

1. Loads the Amazon Beauty review dataset.
2. Prepares Dataset A and Dataset B.
3. Creates training and validation splits.
4. Fine-tunes the base Qwen model using Supervised Fine-Tuning (SFT).
5. Saves model checkpoints and training loss logs.
6. Evaluates the base and fine-tuned models using the shared evaluation benchmark.

**Important:** Set `QUICK_TEST = False` to run the full experiments. Quick testing is intended only for debugging and is not used for final experimental results.

Dataset A represents the original training dataset, while Dataset B incorporates modifications intended to improve training coverage, instruction-following, and general-purpose capabilities.

### 2. RAG Notebook

Open `02_RAG_Student.ipynb`.

This notebook:

1. Loads the Amazon Beauty review data.
2. Builds a retrieval system using customer reviews.
3. Retrieves relevant review passages for each question.
4. Supplies retrieved passages as context to the base language model.
5. Evaluates RAG responses using the shared evaluation benchmark.
6. Saves evaluation results and raw model responses.

The notebook investigates both TF-IDF and embedding-based retrieval approaches.

The RAG implementation uses the base model with retrieved review passages rather than loading the fine-tuned SFT checkpoints.

## Loading the Fine-Tuned Models

The fine-tuned models are saved in their respective model directories.

The following example uses Hugging Face Transformers to load a saved model:

```python
from transformers import AutoTokenizer, AutoModelForCausalLM
import torch

model_path = "models/genai_full_sft_B"

tokenizer = AutoTokenizer.from_pretrained(model_path)

model = AutoModelForCausalLM.from_pretrained(
    model_path,
    torch_dtype="auto",
    device_map="auto"
)

model.eval()
```

To load Dataset A instead, change the model path to:

```python
model_path = "models/genai_full_sft_A"
```

Make sure the selected directory contains the model configuration, tokenizer files, and saved model weights. If the directory contains only training checkpoints, use the completed checkpoint directory instead.

## Evaluation

All models are evaluated using the same 200-question benchmark to support consistent comparisons.

The benchmark covers:

- Beauty product sentiment
- Evidence identification
- Rating comparisons
- Abstention when evidence is insufficient
- General knowledge
- Mathematics
- Python
- Reading comprehension

Evaluation results include accuracy comparisons, raw model responses, and failure analyses.

## Training Logs

Training loss histories are provided in:

- `outputs/sft_A_loss.csv`
- `outputs/sft_B_loss.csv`

These files can be used to examine training progress and compare loss behavior across the two fine-tuning experiments.

## Reproducibility

To reproduce the experiments:

1. Set up Google Colab with a GPU runtime.
2. Make the project datasets and utility files accessible.
3. Run the fine-tuning notebook with `QUICK_TEST = False`.
4. Save the resulting model checkpoints and training logs.
5. Run the RAG notebook using the original review dataset.
6. Evaluate the systems using the shared 200-question benchmark.
7. Compare the base model, original FT-A, modified FT-A, FT-B, and RAG results.

All experiments use the same base model and shared evaluation benchmark to support a consistent comparison.