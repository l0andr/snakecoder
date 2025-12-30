# Snakecoder

Snakecoder is a Large Language Model (LLM) project focused on **generating Snakemake rules** and assisting with **building Snakemake pipelines**.

**Current version:** `0.1.0` (see `version.py`)

## What’s in this repository

This repo currently contains:

- **Training data acquisition** utilities that download and clone Snakemake workflows from GitHub (with optional sparse checkout).
- **A lightweight evaluation harness** that runs a local GGUF model (via `llama-cpp-python`) on an MBPP-style Python function-completion benchmark, then validates outputs and aggregates results.

For a deeper, script-by-script walkthrough, see `docs/REPOSITORY_ANALYSIS.md`.

## Repository layout

- **`data_acquisition/`**: scripts to fetch Snakemake workflows from GitHub
  - `data_download.sh`: example “download and crawl” driver script
  - `train_data_web_crawler.py`: reads a workflow catalog (`data.js`) and clones repositories (optionally sparse)
- **`datasets/mbpp/`**: a collection of Python “fill-in-the-function” tasks:
  - each file contains a function stub ending with `pass`
  - followed by embedded asserts inside `check(...)` and `test_check()`
- **`mbpp_test.py`**: runs a GGUF model over `datasets/mbpp/` and writes generated `.py` solutions
- **`mbpp_test_check.py`**: loads generated `.py` files, executes `test_check()` in an isolated process with a timeout, and writes a CSV summary
- **`test_analysis.py`**: reads the CSV and plots success rates (requires `matplotlib`)
- **`requirements.txt`**: Python dependencies used by the scripts

## Setup

Create a virtual environment and install dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Notes:
- `llama-cpp-python` may require a working C/C++ toolchain depending on your platform and how it’s installed.
- `.gguf` model files are ignored by `.gitignore`.

## Training data acquisition (Snakemake workflow crawler)

The crawler expects a `data.js` file from the Snakemake workflow catalog and clones repositories listed there.

Example (as provided):

```bash
bash data_acquisition/data_download.sh
```

What it does:
- downloads a workflow catalog (`data.js`)
- clones workflows into output directories at different star thresholds
- can optionally do a “partial” clone (sparse checkout) to keep only relevant workflow files

If you run into JSON parse errors, ensure `data.js` is downloaded as a **raw** file (not a GitHub HTML “blob” page).

Key crawler options (`data_acquisition/train_data_web_crawler.py`):
- `-data_file`: path to `data.js`
- `-output_dir`: where repos are cloned
- `--stars_min`: minimum GitHub stars
- `--standart`: only “standardized” workflows from the catalog
- `--partial`: sparse checkout (keep only Snakefiles / rules / config / README)

## Evaluation (MBPP-style function completion)

### 1) Generate solutions with a GGUF model

Run inference over all tasks in `datasets/mbpp/`:

```bash
python mbpp_test.py \
  --indir datasets/mbpp \
  --outdir temp \
  --gguf_model /path/to/model.gguf \
  --llama_temperature 0.2 \
  --llama_random_seed 2 \
  --llama_max_tokens 200
```

Outputs:
- files are written under `temp/<model_name>/`
- output filenames include generation parameters when set: `_t<temp>_s<seed>_k<top_k>_p<top_p>`

How prompting works (important if you change dataset format):
- `mbpp_test.py` builds a prompt from the first `def ...` line through (but not including) the line containing `pass`
- it appends model output, strips any `if __name__ == "__main__":` block produced by the model, then re-attaches the original `check(...)` / `test_check()` code

### 2) Validate generated files and write a CSV

```bash
python mbpp_test_check.py \
  --indir temp/<model_name> \
  --outfile results.csv
```

The checker:
- tries to recover any valid `def ...` blocks from generated files
- runs `test_check()` (if present) in a separate process
- enforces a short time limit (currently ~2 seconds) to reduce the risk of hangs
- outputs a CSV with columns like: `filename`, `test_id`, `t`, `s`, `k`, `p`, `result`, `error`

### 3) Plot / analyze results

```bash
python test_analysis.py -testfile results.csv -outfile results.png
```

## Security / safety notes

**Do not run untrusted model outputs on your host machine.** This repository executes model-generated Python code for evaluation. While `mbpp_test_check.py` suppresses output and uses a subprocess + timeout, it is not a complete sandbox. Prefer running evaluation inside a container/VM.

Platform note: `mbpp_test_check.py` sets the multiprocessing start method to `fork`, which works on Linux and is typically unavailable on Windows.

## License

This project is licensed under the MIT License (see `LICENSE`).
