# decide_amox: quick install (Windows)

1. **DuckDB:** install the DuckDB CLI **2.0.1** from https://github.com/duckdb/duckdb/releases/tag/v2.0.1. Other versions do not load this extension.
2. **`cuda12` zip only:** keep `cublas64_12.dll` and `cublasLt64_12.dll` in the same folder as `decide_amox.duckdb_extension`; the extension looks for them there. If you `INSTALL` the file, also copy the DLLs to the folder where DuckDB installs it (`%USERPROFILE%\.duckdb\extensions\v2.0.1\windows_amd64\`). You need an up-to-date NVIDIA driver; the CUDA Toolkit is not needed.
3. **Load the extension:**
   ```
   duckdb -unsigned
   LOAD 'C:/path/to/this/folder/decide_amox.duckdb_extension';
   SELECT amox_version();
   ```
   With the `cuda12` zip, `amox_version()` must list `CUDA`.
4. **Classify:**
   ```
   SELECT amox_yes_no('Lose 15 kg in 7 days', 'Does this ad promise miraculous results?');
   ```
   The first query downloads the `onejev-4b` model (2.7 GB). To use models copied by hand, without internet, see https://github.com/DSandovalFlavio/desision_model_extension_duckdb/blob/HEAD/docs/OFFLINE.md

Spanish version: `LEEME.md` in this zip. Full documentation: https://github.com/DSandovalFlavio/desision_model_extension_duckdb
