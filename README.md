# decide_amox

**English** · [Español](README.es.md)

[![CI](https://github.com/DSandovalFlavio/desision_model_extension_duckdb/actions/workflows/MainDistributionPipeline.yml/badge.svg)](https://github.com/DSandovalFlavio/desision_model_extension_duckdb/actions/workflows/MainDistributionPipeline.yml)
[![Release](https://github.com/DSandovalFlavio/desision_model_extension_duckdb/actions/workflows/Release.yml/badge.svg)](https://github.com/DSandovalFlavio/desision_model_extension_duckdb/actions/workflows/Release.yml)
![DuckDB](https://img.shields.io/badge/DuckDB-2.0.1-yellow)
![License](https://img.shields.io/badge/license-MIT-blue)

**Classify text from SQL, locally, in Spanish or English**, with decision models. A DuckDB 2.0 extension for labelling ads, keywords, comments or tickets without sending data to any API.

```sql
SELECT text, sentiment, sentiment_confidence
FROM (VALUES
    ('Loved it, it arrived a day early and well packed'),
    ('Terrible service: nobody answers and my order never arrived'),
    ('Do you ship to Canada?'),
    ('The product is good, but shipping took three weeks')
) t(text) DECIDE (
    CHOOSE 'What sentiment does this comment express about the brand?' AMONG (
        positive 'Favourable opinion: satisfaction, praise or recommendation',
        negative 'Complaint, anger, disappointment or criticism (including sarcasm)',
        neutral  'Question, fact or informative comment',
        mixed    'Clearly combines positive and negative aspects'
    ) AS sentiment
    GIVEN text
);
```

| text | sentiment | sentiment_confidence |
|---|---|---|
| Loved it, it arrived a day early and well packed | positive | 0.99 |
| Terrible service: nobody answers and my order never arrived | negative | 0.99 |
| Do you ship to Canada? | neutral | 0.99 |
| The product is good, but shipping took three weeks | mixed | 0.81 |

- **Local and private:** the model runs on your machine, on an NVIDIA GPU or on the CPU. Your texts never leave it.
- **One forward pass per decision, no text generation:** the model returns a probability for every option and a confidence you can use to send doubtful cases to manual review.
- **OneJev1.6 models** (Apache‑2.0, commercial use allowed) in three sizes. On our Spanish marketing set, the 4B scored **96 %** ([evaluation](docs/EVALUATION.md)).
- **Verified integrity:** models are downloaded from Hugging Face and their SHA‑256 is checked before use.

## Installation

You need the [DuckDB CLI **2.0.1**](https://github.com/duckdb/duckdb/releases/tag/v2.0.1). The extension only loads in that exact version. Nothing has to be compiled.

### Windows with an NVIDIA GPU (recommended)

1. Download `decide_amox-<version>-windows_amd64-cuda12.zip` (~750 MB, because it carries the kernels for four GPU generations plus cuBLAS) from [Releases](https://github.com/DSandovalFlavio/desision_model_extension_duckdb/releases).
   - Works with GTX 10xx, RTX 20xx, 30xx and 40xx, and RTX Ada.
   - You need an up-to-date NVIDIA driver; you do **not** need the CUDA Toolkit.
2. Unzip it and keep `decide_amox.duckdb_extension` and the two cuBLAS DLLs (`cublas64_12`, `cublasLt64_12`) together: the extension looks for them in its own folder. If you `INSTALL` the file, copy the DLLs to the folder where DuckDB installs it (`~/.duckdb/extensions/v2.0.1/windows_amd64/`).
3. Start DuckDB allowing unsigned extensions and load it:
   ```powershell
   duckdb -unsigned
   ```
   ```sql
   LOAD 'C:/path/to/zip/decide_amox.duckdb_extension';
   SELECT amox_version();   -- "backends" must list CUDA
   ```

### Without an NVIDIA GPU (Windows, Linux, macOS)

- **Soon, signed by DuckDB and without `-unsigned`:**
  ```sql
  INSTALL decide_amox FROM community;
  LOAD decide_amox;
  ```
  It is awaiting acceptance in *DuckDB Community Extensions*; see [docs/PUBLISHING.md](docs/PUBLISHING.md). That build uses the CPU on Windows and Linux, and the Apple GPU (Metal) on macOS.
- **Meanwhile, on Windows:** use `decide_amox-<version>-windows_amd64-cpu.zip` from [Releases](https://github.com/DSandovalFlavio/desision_model_extension_duckdb/releases), with the same steps 2–3 but no DLLs.

### Set it up once

Create `C:\Users\<user>\.duckdbrc` (DuckDB runs it at startup):

```sql
LOAD 'C:/decide_amox/decide_amox.duckdb_extension';
```

To avoid typing `-unsigned` every time, create a shortcut `duckdb-amox.bat` containing `duckdb.exe -unsigned %*`.

### Why `-unsigned`?

DuckDB only signs extensions built by its own CI, and that CI has no CUDA. The GPU build is compiled and published automatically by **this repository's CI** from the code you see here. You can check every zip against the `.sha256` file next to it in the release.

## Getting started

Every example writes its data inside the query: copy and paste it into DuckDB as is, without loading any file. The only download is the model, the first time.

```sql
-- 1) Download the default model (onejev-4b, 2.7 GB). It is also downloaded on the first query.
SELECT amox_download();

-- 2) Sample data
CREATE TABLE ads AS FROM (VALUES
    ('Flights to Cancun from $199. Book today, pay in monthly instalments'),
    ('Running shoes 40% off. Free shipping nationwide'),
    ('Credit card with no annual fee. Apply online in 5 minutes'),
    ('Lose 15 kg in 7 days with no diet or exercise thanks to this pill')
) t(ad);

CREATE TABLE tickets AS FROM (VALUES
    ('Double charge', 'I was charged twice for my November subscription. Please refund one of the charges.'),
    ('Cannot log in', 'The app says "wrong password" even though I changed it yesterday.'),
    ('Plan for our company', 'We are 40 people in the office, do you have a business plan with invoicing?')
) t(subject, message);

-- 3) Pick one option: MAP name -> description
SELECT ad, r.choice AS industry, r.confidence, r.probabilities['travel'] AS p_travel
FROM (SELECT ad,
             amox_choose(ad, 'Which industry does this ad belong to?', MAP {
                 'fashion': 'Clothing, footwear or accessories',
                 'travel':  'Flights, hotels or holiday packages',
                 'finance': 'Banks, cards, loans or insurance',
                 'health':  'Medicines, supplements, diets or treatments'}) AS r
      FROM ads);
-- travel, fashion, finance, health

-- 4) Yes/no question: probability of "yes"
SELECT ad, amox_yes_no(ad, 'Does this ad promise miraculous or misleading health results?') AS p_yes
FROM ads;
-- 0.0, 0.01, 0.0 and 0.97 for the pill

-- 5) Several questions at once, several columns as context
SELECT subject, team, team_confidence, refund
FROM tickets DECIDE (
    CHOOSE 'Which team should handle this message?' AMONG (
        billing 'Charges, invoices or refunds',
        support 'Bugs, errors or login problems',
        sales   'Quotes, plans or new purchases') AS team,
    ASK 'Is the customer asking for a refund?' AS refund
    GIVEN subject, message
);
-- billing (refund = true), support, sales
```

The results noted in the comments are those of the default model, `onejev-4b`; with another model the confidences change slightly.

Full reference for functions, the clause and settings: **[docs/REFERENCE.md](docs/REFERENCE.md)**.

## Models

| Model | Download | Accuracy (Spanish marketing set) | Use it for |
|---|---|---|---|
| `onejev-0.8b` | 0.8 GB | 85.8 % | High volume, CPU or small GPU |
| **`onejev-4b`** (default) | 2.7 GB | **96.0 %** | General use |
| `onejev-9b` | 5.6 GB | 100 % on the 95 ads evaluated | Best quality (8 GB GPU) |

```sql
SET amox_model = 'onejev-9b';                                  -- for the session
SELECT amox_choose(ad, 'Industry?', ['fashion', 'travel', 'finance', 'health'], 'onejev-0.8b') FROM ads;  -- for one query
SELECT * FROM amox_models();                                   -- downloaded, loaded, URL, SHA-256
```

- **Where they are stored:** by default in `~/.duckdb/decide_amox/models`. Change it with `SET amox_model_dir`.
- **No access to Hugging Face** (for example on a corporate network): copy the `.gguf` files over Drive or USB and follow **[docs/OFFLINE.md](docs/OFFLINE.md)**.

## Performance

- **The GPU makes the difference.** With the release's `cuda12` zip, 226 texts with `onejev-0.8b` took **72 s on a modest GPU** (Quadro P600, 2 GB) versus 383 s on the CPU (i3‑8100), with the same answers. Current GPUs are faster still.
- **Keep option descriptions short.** The question and options are processed for every row and often weigh more than the text itself.
- **Repeated texts and repeated queries are free:** they are deduplicated and cached.
- **Measuring:** `SELECT * FROM amox_stats();` shows tokens/s, decisions/s, cache hits and the loaded model.
- **GPU out-of-memory errors:** `SET amox_parallel = 8; SET amox_kv_cache = 'q8_0';`.

## Documentation

| Document | Contents |
|---|---|
| [docs/REFERENCE.md](docs/REFERENCE.md) | Functions, the `DECIDE` clause, settings and outputs |
| [docs/OFFLINE.md](docs/OFFLINE.md) | Distributing models and the extension without internet |
| [docs/EVALUATION.md](docs/EVALUATION.md) | How the model was chosen, and results |
| [docs/BUILDING.md](docs/BUILDING.md) | Building from source, CI and how to publish a release |
| [docs/PUBLISHING.md](docs/PUBLISHING.md) | Publishing to DuckDB Community Extensions |
| [docs/DESIGN.md](docs/DESIGN.md) | Research, design decisions and measurements (Spanish only) |
| [CHANGELOG.md](CHANGELOG.md) · [SECURITY.md](SECURITY.md) | Versions and security |

Every document also has a Spanish version: [README.es.md](README.es.md) and [docs/es/](docs/es/).

## Status

Version **0.1.1** (for DuckDB 2.0.1). For DuckDB 2.0.0 use 0.1.0. Changes in [CHANGELOG.md](CHANGELOG.md).

- **Verified:**
  - The CI builds and passes the tests on Linux (amd64 and arm64), macOS (arm64) and Windows (amd64).
  - The Windows zip produced by the CI was tested with the official DuckDB 2.0.1.
  - Exact parity with the OneJev reference implementation: identical prompts and identical predictions.
- **Current state of each build:** in the badges above.

## Licenses

- **decide_amox:** MIT ([LICENSE](LICENSE)).
- **OneJev1.6 models:** Apache‑2.0 (OmniJev). The GGUF files are by mradermacher.
- **Includes** llama.cpp (MIT), the `DECIDE` grammar adapted from duckdb-decide_onnx (MIT) and the OneJev prompt format (Apache‑2.0). Details in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
- **The CUDA zips** include redistributable NVIDIA DLLs (NVIDIA CUDA EULA).
