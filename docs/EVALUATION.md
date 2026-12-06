# Evaluation: how the model was chosen

**English** · [Español](es/EVALUATION.md)

Open decision models with a commercial license were compared, plus untuned Qwen3.5 as a baseline, on **226 synthetic Spanish marketing examples**:

| Task | Examples | Classes |
|---|---|---|
| Industry of Google Ads ads | 100 | 10 |
| Search intent of keywords | 48 | 4 |
| Sentiment of comments (with sarcasm and mixed cases) | 48 | 4 |
| Does the ad violate policies? | 30 | yes/no |

| Model | Accuracy | Macro‑F1 (mean of the 4 tasks) |
|---|---|---|
| **OneJev1.6‑4B** (default) | **96.0 %** | **0.964** |
| Qwen3.5‑4B (untuned) | 90.7 % | 0.881 |
| OneJev1.6‑0.8B | 85.8 % | 0.843 |
| vela3‑fast‑multilingual (the one in duckdb-decide_onnx) | 62.4 % | 0.616 |
| Qwen3.5‑0.8B (untuned) | 51.8 % | 0.453 |

OneJev1.6‑9B was only evaluated on the first 95 ads: it got 100 %, against 94.7 % for the 4B on those same examples.

**How to read these numbers:** the set is synthetic and small. It is useful to compare models with each other, but it does not guarantee the same accuracy on your data. Before using the extension in production, label a sample of your own (200–300 rows) and measure.

- Per-task detail, errors and calibration: [eval/RESULTS.md](../eval/RESULTS.md) (Spanish).
- Full research and decisions: [DESIGN.md](DESIGN.md) (Spanish).

## Reproducing it

Requires Python 3.11+ and `llama-server` b12521 ([llama.cpp releases](https://github.com/ggml-org/llama.cpp/releases/tag/b12521)) in `tools/llama-b12521-cuda12/`, or the path you give with `--server`.

```powershell
python -m venv .venv
```

```powershell
.venv\Scripts\pip install jinja2 huggingface_hub onnxruntime tokenizers duckdb numpy
```

```powershell
.venv\Scripts\python eval\download_models.py
```

```bash
bash eval/run_all.sh
```

```powershell
.venv\Scripts\python eval\report.py
```

The harness (`eval/run_eval.py`) replicates the extension's prompt format and letter readout. `test/parity/` checks that both match.
