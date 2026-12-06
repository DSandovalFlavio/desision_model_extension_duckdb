# Offline use (machines without access to Hugging Face or GitHub)

**English** · [Español](es/OFFLINE.md)

None of this requires compiling: the `.gguf` models are ready-to-use files, and the extension comes prebuilt in the [Releases](https://github.com/DSandovalFlavio/desision_model_extension_duckdb/releases).

## 1. Prepare a folder to share (Drive, USB, network)

```
decide_amox/
  decide_amox.duckdb_extension          <- from the release zip (cuda12 or cpu)
  cublas64_12.dll  cublasLt64_12.dll   <- cuda12 variant only
  modelos/
    LEEME.txt                           <- "OneJev1.6 (OmniJev), Apache-2.0" + link to the license
    onejev-0.8b/OneJev1.6-0.8B.Q8_0.gguf
    onejev-4b/OneJev1.6-4B.Q4_K_M.gguf
    onejev-9b/OneJev1.6-9B.Q4_K_M.gguf
```

- **Where the models come from:** any machine that already downloaded them (`~/.duckdb/decide_amox/models/`). Do not copy the `.verified` files.
- **License:** the weights are Apache‑2.0, which allows redistribution as long as the license notice is included. Also check that your company's policy allows sharing files that way.

## 2. On each machine

1. Install the [DuckDB CLI 2.0.1](https://github.com/duckdb/duckdb/releases/tag/v2.0.1).
2. Copy the folder to a local disk, for example `C:\decide_amox`.
3. With the `cuda12` variant, keep both DLLs in the same folder as `decide_amox.duckdb_extension` (the extension looks for them there).
4. Create `C:\Users\<user>\.duckdbrc`:
   ```sql
   LOAD 'C:/decide_amox/decide_amox.duckdb_extension';
   SET amox_auto_download = false;            -- never try Hugging Face
   SET amox_model_dir = 'C:/decide_amox/modelos';
   ```
5. Start DuckDB with `duckdb -unsigned`. The release builds are not signed by DuckDB; see the README.

The first time each model is used, the extension **checks its SHA‑256** (a few seconds) and leaves a `.verified` stamp. If a copy arrived corrupted or incomplete, you get a clear error instead of wrong results.

## Google Drive for desktop

You can point `amox_model_dir` straight at the synced folder. Mark it **"Available offline"**: if a file is not fully downloaded, the model does not load.
