# Security

**English** · [Español](SECURITY.es.md)

## What the extension does on your machine

- **Network:** it only downloads the model files from Hugging Face (`huggingface.co/mradermacher/OneJev1.6-*-GGUF`), through DuckDB's official `httpfs` extension, and only when a model is not on disk. With `SET amox_auto_download = false` it does not use the network. **It never sends your data.**
- **Model integrity:**
  - The URL, size and **SHA‑256** of every model are pinned in the code ([`src/decide_models.cpp`](src/decide_models.cpp)).
  - Downloads go to a temporary file and are renamed only if the hash matches.
  - Files already on disk are verified before their first use.
  - `amox_model_path` is the exception: it points at an explicit file and is **not** verified.
- **Disk:** it only writes to `amox_model_dir` (by default `~/.duckdb/decide_amox/models`).

## Binaries

- **GitHub Releases:** the zips are built by the [`Release.yml`](.github/workflows/Release.yml) workflow from the tagged code, and each comes with its `.sha256`. They are not signed by DuckDB, which is why they are loaded with `-unsigned`. Only load them if they come from this repository.
- **Community Extensions:** the *community* build, once published, is built and signed by DuckDB's CI.

## Reporting a problem

Open an *issue* on GitHub or, if it is sensitive, use the repository's **Security → Report a vulnerability**.
