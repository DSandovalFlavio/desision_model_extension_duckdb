# decide_amox SQL reference

**English** · [Español](es/REFERENCE.md)

Every function and setting is prefixed with `amox_`, so it does not clash with other decision extensions (`decide`, `decide_onnx`).

## Sample data

The examples on this page use these tables. Paste them into DuckDB to try the examples without loading any file:

```sql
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

CREATE TABLE keywords AS FROM (VALUES
    ('how does a credit card work'),
    ('buy nike air max size 10'),
    ('best all inclusive hotels in cancun reviews')
) t(keyword);
```

## Decisions

### `amox_choose(text, question, options [, model])`

Picks one option for each row.

| Argument | Type | Description |
|---|---|---|
| `text` | `VARCHAR` | What the model reads (the "state") |
| `question` | `VARCHAR` | The instruction, in Spanish or English |
| `options` | `MAP(VARCHAR, VARCHAR)` or `VARCHAR[]` | `MAP {'name': 'description', ...}` (recommended) or `['a', 'b']` with names only. 2 to 26 options, no duplicates |
| `model` | `VARCHAR`, optional | `'onejev-0.8b'`, `'onejev-4b'` or `'onejev-9b'`; when omitted, `amox_model` is used |

Returns `STRUCT(choice VARCHAR, confidence DOUBLE, probabilities MAP(VARCHAR, DOUBLE))`. If `text`, `question` or `options` is NULL, the result is NULL.

```sql
SELECT keyword, (amox_choose(keyword, 'Search intent?', MAP {
          'informational': 'Wants to learn something or answer a question',
          'transactional': 'Wants to buy or sign up now',
          'research':      'Compares options before deciding on a purchase'})).choice AS intent
FROM keywords;
-- informational, transactional, research
```

### `amox_yes_no(text, question [, model])`

Probability that the answer is "yes", as a `DOUBLE` between 0 and 1.

```sql
SELECT ad FROM ads
WHERE amox_yes_no(ad, 'Does this ad promise miraculous or misleading health results?') >= 0.7;
-- only the pill
```

### The `DECIDE` clause

```sql
FROM <table | subquery | function> DECIDE (
    CHOOSE <question> AMONG (<option> ['description'], ...) AS <name>,
    ASK    <question> AS <name>,
    ...
    GIVEN <expression> [AS <alias>], ...
) [alias]
```

- **Columns it adds:**
  - Each `CHOOSE … AS x` adds `x`, `x_confidence` and `x_probabilities`.
  - Each `ASK … AS y` adds `y` (`BOOLEAN`, p ≥ 0.5), `y_confidence` and `y_probabilities` (`MAP` with `yes`/`no`).
- **`GIVEN`:**
  - With a single expression, the model reads its text as is.
  - With several, the model reads a JSON object indented by 2 with those names; that is the format OneJev was trained on. You can see it with `amox_state(struct_pack(...))`.
- **Function forms of the same syntax:**
  ```sql
  SELECT subject,
         amox_choose('Which team should handle this message?' AMONG (
             billing 'Charges, invoices or refunds',
             support 'Bugs, errors or login problems',
             sales   'Quotes, plans or new purchases') GIVEN subject, message).choice AS team,
         amox_yes_no('Is the customer asking for a refund?' GIVEN message) AS p_refund
  FROM tickets;
  ```
- **Same engine:** the clause is rewritten to `amox_choose` and `amox_yes_no`, so it shares batches and the cache with them.
- **Activation:** the grammar becomes active on the query **after** `LOAD`. In the CLI, do not put `LOAD` and `DECIDE` in the same `-c` string; use `-cmd "LOAD …"` or `.duckdbrc`.

## Models and download

| Function | Returns | Description |
|---|---|---|
| `amox_models()` | table | `model`, `is_default`, `is_current`, `family`, `size`, `quant`, `file_mb`, `license`, `notes`, `url`, `sha256`, `local_path`, `downloaded`, `loaded` |
| `amox_download([model])` | `VARCHAR` | Downloads (or verifies) the model and returns its local path. Without an argument, uses the session model |

## Diagnostics

| Function | Returns | Description |
|---|---|---|
| `amox_stats()` | table | `decisions`, `cache_hits`, `deduplicated`, `evaluated`, `prompt_tokens`, `truncated`, `process_calls`, `seconds`, `tokens_per_s`, `decisions_per_s`, `loaded_model` |
| `amox_clear_cache()` | `BOOLEAN` | Empties the answer cache and resets the statistics |
| `amox_version()` | `VARCHAR` | Version, llama.cpp build and available backends (`CUDA`, `Metal`, `CPU`…) |
| `amox_prompt(text, question, options)` / `amox_prompt(text, question)` | `VARCHAR` | The exact prompt the model sees |
| `amox_state(value)` | `VARCHAR` | How a value is shown to the model: text as is, anything else as JSON indented by 2 |
| `amox_tokenize(text [, model])` | `INTEGER[]` | The text's tokens in the model's vocabulary |

## Settings (`SET …`)

| Setting | Default | Description |
|---|---|---|
| `amox_model` | `onejev-4b` | Session model |
| `amox_model_dir` | `~/.duckdb/decide_amox/models` | GGUF folder: `<dir>/<file>` or `<dir>/<model>/<file>` |
| `amox_model_path` | empty | Explicit path to the session model's GGUF (no hash check) |
| `amox_auto_download` | `true` | Download missing models from Hugging Face |
| `amox_parallel` | `16` | Texts evaluated together per model call |
| `amox_batch_tokens` | `4096` | Tokens per call; also the size of the shared KV cache |
| `amox_gpu_layers` | `-1` | Layers on the GPU (`-1` = all, `0` = CPU only) |
| `amox_kv_cache` | `f16` | `q8_0` reduces VRAM |
| `amox_threads` | `0` | CPU threads (`0` = all) |
| `amox_max_tokens` | `1024` | Maximum tokens per prompt; longer texts are truncated |
| `amox_cache_size` | `100000` | Answers kept in the LRU cache (`0` = no cache) |

Changing `amox_model`, `amox_parallel`, `amox_batch_tokens`, `amox_gpu_layers`, `amox_threads` or `amox_kv_cache` reloads the model on the next query. Only one model is loaded at a time per process.

Environment variable `DECIDE_AMOX_VERBOSE=1`: prints llama.cpp's logs, useful to diagnose the GPU.

## How the model decides

- **Prompt:** OneJev's `qev-labels-v2` format. Options are labelled A, B, C…, and each option's probability is the softmax of its letter's logits in a single forward pass. To see the exact prompt, use `amox_prompt(...)`.
- **Calibration:** the probabilities are not calibrated for your data. Before fixing thresholds, such as "review by hand when `confidence < 0.65`", check them against a labelled set.
- **Language:** the question and descriptions can be in Spanish or English. In the evaluation, Spanish questions worked well with Spanish texts.
