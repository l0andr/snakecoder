# Repository analysis: Snakecoder

## Goal of the project

This repository is organized around the “Snakecoder” idea: using a local LLM to help write **Snakemake rules / workflows**, supported by:

- a **training-data acquisition** crawler that collects real-world Snakemake repositories from GitHub
- a **code-generation evaluation** harness that measures how well a model completes Python function stubs on an MBPP-style benchmark

The repo is primarily **scripts + datasets**, not a packaged Python library.

## Key workflows

### 1) Collect Snakemake workflows for training

Files:
- `data_acquisition/data_download.sh`
- `data_acquisition/train_data_web_crawler.py`

Data flow:
1. Obtain `data.js` from the Snakemake workflow catalog.
2. Parse it into a list of repositories, optionally filtering by:
   - standardized workflows (`--standart`)
   - minimum stars (`--stars_min`)
3. Clone repositories to an output directory:
   - full clone (default), or
   - sparse clone (`--partial`) to keep only workflow-relevant paths (Snakefile, `workflow/rules`, `config`, README, etc.).

Operational notes:
- The crawler verifies repository accessibility with a `HEAD` request before cloning.
- Cloning is parallelized via a thread pool.
- Partial clones use `git clone --filter=blob:none --sparse` followed by `git sparse-checkout set ...`.

### 2) Evaluate a GGUF model on MBPP-style tasks

Files:
- `datasets/mbpp/*.py`
- `mbpp_test.py`
- `mbpp_test_check.py`
- `test_analysis.py`

Data flow:
1. **Prompt construction** (`mbpp_test.py`):
   - For each dataset file, the prompt is extracted from the first `def ...` line up to (but not including) the first line containing `pass`.
2. **Inference**:
   - A GGUF model is loaded with `llama-cpp-python` (`llama_cpp.Llama`).
   - The prompt is completed with configurable decoding parameters (temperature, top-k, top-p, etc.).
3. **Output writing**:
   - The generated completion is appended to the original prompt.
   - Any `if __name__ == "__main__":` block emitted by the model is stripped.
   - The original test code (`check(...)`, `test_check()`) is appended back.
4. **Validation** (`mbpp_test_check.py`):
   - Loads each generated file, tries to recover valid function blocks, then runs `test_check()` in a separate process with a short timeout.
   - Produces a CSV summary (pass/fail + error + decoding metadata parsed from filenames).
5. **Analysis / plots** (`test_analysis.py`):
   - Aggregates success by temperature and plots multiple views using `matplotlib`.

## Dataset format (MBPP-style)

Each file under `datasets/mbpp/` follows a common structure:

- A single target function stub:
  - includes a docstring that describes the task
  - ends with `pass` (the model is expected to replace this with an implementation)
- A `check(candidate)` function containing `assert ...` test cases
- A `test_check()` entrypoint that calls `check(<target_function>)`

## Practical considerations / gotchas

- **Executing generated code is risky**: the checker uses a subprocess + timeout, but it is not a full sandbox.
- **Platform behavior**:
  - `mbpp_test_check.py` sets multiprocessing start method to `fork` (works on Linux, typically not available on Windows).
- **Reproducibility**:
  - output filenames encode decoding settings (`_t`, `_s`, `_k`, `_p`) and are parsed back by `mbpp_test_check.py`.
- **Crawler inputs**:
  - `data_download.sh` must download `data.js` as a raw JS/JSON payload (downloading an HTML “blob” page will break parsing).

## Suggested improvements (optional)

If you plan to evolve this repo beyond scripts, common next steps:

- Add a `pyproject.toml` and turn the scripts into a small CLI package (e.g. `snakecoder-eval`, `snakecoder-crawl`).
- Add a containerized evaluation environment (Dockerfile) to reduce risk when executing generated code.
- Improve sparse-checkout path configuration and make it configurable from CLI.
- Add a short “contributing” guide and a minimal CI that runs static checks (format/lint) on the scripts.

