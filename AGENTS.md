# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

Snakecoder is a Python-based LLM evaluation toolkit for benchmarking code-generation models on the MBPP dataset. There are no web servers, databases, or Docker services — it is a collection of standalone CLI scripts.

### Running the scripts

- **`mbpp_test.py`** — runs LLM inference on the 400 MBPP problems. Requires a user-supplied GGUF model file via `--gguf_model <path>`. Without a model, this script cannot run.
- **`mbpp_test_check.py`** — validates LLM-generated code files and produces a CSV summary. Example: `python3 mbpp_test_check.py --indir datasets/mbpp --outfile results.csv`
- **`test_analysis.py`** — produces plots from the CSV output of `mbpp_test_check.py`. Requires result data with temperature/seed metadata in filenames (from actual LLM runs, not raw dataset stubs).
- **`data_acquisition/train_data_web_crawler.py`** — crawls GitHub for Snakemake repos. Requires network access.

### Linting

No project-specific linter config exists. Use `python3 -m flake8 --max-line-length 150` to lint the Python source files. Pre-existing style warnings are numerous but non-blocking.

### Key caveats

- GGUF model files (`*.gguf`) are gitignored and must be obtained externally to run `mbpp_test.py`.
- `test_analysis.py` will error on data that lacks temperature/seed metadata in filenames (e.g., raw dataset files). It is only usable on output from `mbpp_test.py`.
- The `pyqt5` dependency is for the matplotlib Qt backend; it is not used directly by any script.
- `data_acquisition/train_data_web_crawler.py` has pre-existing `SyntaxWarning` messages from invalid escape sequences in string literals — these do not affect functionality.
