# Building, CI and releases

**English** · [Español](es/BUILDING.md)

You do not need any of this to **use** the extension: the binaries come from GitHub Actions (see the [README](../README.md)). This document is for whoever changes the code or publishes versions.

## How it is built on GitHub

| Workflow | When it runs | What it does |
|---|---|---|
| [`MainDistributionPipeline.yml`](../.github/workflows/MainDistributionPipeline.yml) | Every push and PR | Builds with DuckDB's official pipeline (`extension-ci-tools@v2.0-cyanoptera`) for Linux (amd64 and arm64), macOS (arm64) and Windows (amd64), CPU only (Metal on macOS), and runs `test/sql/*.test`. It is the same process *Community Extensions* uses to sign |
| [`Release.yml`](../.github/workflows/Release.yml) | When a **Release is published**, or by hand from *Actions* | Builds the Windows `cpu` and `cuda12` variants (CUDA 12.4, architectures `61;75;86;89`) and uploads the zips and their `.sha256` files to the release. When run by hand, the zips are kept as workflow *artifacts* |

### Publishing a version

1. Bump `EXTENSION_VERSION` in [`extension_config.cmake`](../extension_config.cmake) and add the entry to [`CHANGELOG.md`](../CHANGELOG.md).
2. Check that the branch's CI is green.
3. On GitHub: **Releases → Draft a new release**, create the tag `vX.Y.Z` and press **Publish**.
4. The *Release* workflow attaches the zips when it finishes. The CUDA variant takes 1–2 hours; it is free on public repositories.
5. If the extension is already in *Community Extensions*, update `repo.ref` in its `description.yml` (see [PUBLISHING.md](PUBLISHING.md)).

## Building locally (Windows)

**Requirements:**
- Git.
- Visual Studio 2022 Build Tools with "Desktop development with C++". It includes MSVC, CMake and Ninja.
- For the GPU: CUDA Toolkit 12.x or 13.x. **CUDA 13 does not support Pascal (GTX 10xx)**; use 12.x for those GPUs.

```powershell
git clone https://github.com/DSandovalFlavio/desision_model_extension_duckdb.git decide_amox
```

```powershell
cd decide_amox
```

```powershell
git submodule update --init --depth 1
```

```powershell
powershell -ExecutionPolicy Bypass -File scripts\build_windows.ps1 -Cuda -CudaArch 89
```

| Option | Effect |
|---|---|
| `-Cuda` | Builds llama.cpp's CUDA backend |
| `-CudaArch "61;75;86;89"` | GPU architectures: `61` Pascal, `75` Turing, `86` Ampere, `89` Ada |
| `-Portable` | No optimisations specific to the build machine's CPU; required to distribute the binary |
| `-Config debug` | Debug build |
| `-Jobs N` | Parallel compile jobs |

- **Time:** the first build takes 30 to 60 minutes (DuckDB + llama.cpp); incremental builds take a few minutes.
- **Output:** `build/release/extension/decide_amox/decide_amox.duckdb_extension`.
- **Version:** the script pins the exact version `v2.0.1` (`DUCKDB_EXPLICIT_VERSION`) and drops the local extension repository (`DUCKDB_CAPABILITIES`). That way the binary loads in the official DuckDB 2.0.1 and installs `httpfs` from the official repository.

## Building locally (Linux / macOS)

```bash
git submodule update --init --depth 1
```

```bash
GEN=ninja make release
```

For CUDA on Linux: `EXT_FLAGS="-DDECIDE_WITH_CUDA=ON" GEN=ninja make release`. Not tested outside the CI.

## Tests

| Test | How to run it | Needs a model |
|---|---|---|
| `test/sql/*.test` (sqllogictest) | The CI, with `make test` | No |
| `test/parity/prompt_parity.sql` | `duckdb -unsigned -c ".read test/parity/prompt_parity.sql"`: the 226 prompts must be identical to `llama-server`'s | No |
| `test/parity/e2e_0.8b.sql` + `compare_0.8b.sql` | Probability parity against the Python harness; needs `eval/results.duckdb` | Yes (0.8B) |
| `test/parity/cache_dedup.sql` | Deduplication and cache | Yes (0.8B) |
| `test/manual/*.sql` | `DECIDE` demo and smoke test | Yes |

## Code layout

| File | What it does |
|---|---|
| `src/decide_amox_extension.cpp` | Registers SQL functions and settings; `amox_state` (Python-style JSON) |
| `src/decide_runtime.cpp` | llama.cpp engine: loading, multi-sequence batches, last-token logits, deduplication, LRU cache, statistics |
| `src/decide_prompt.cpp` | `qev-labels-v2` prompt with the Qwen3.5 chat template (byte-identical to the reference) |
| `src/decide_grammar.cpp` | The `DECIDE` clause (PEG grammar) |
| `src/decide_store.cpp` | Download through `httpfs`, SHA‑256, temporary file + rename and `.verified` stamp |
| `src/decide_models.cpp` | The 3 models with pinned URL, size and SHA‑256 |
| `src/decide_dll.cpp` | Windows + CUDA: preloads the cuBLAS DLLs from the extension's folder |
| `third_party/llama.cpp` | **Vendored** copy (not a submodule) of llama.cpp b12521: only CMake, `include/`, `src/`, `vendor/` and the CPU, BLAS, Metal and CUDA backends. See `VENDORED.md` and "Updating llama.cpp" |
| `duckdb`, `extension-ci-tools` | Pinned submodules: v2.0.1 and v2.0-cyanoptera |

## Updating llama.cpp

`third_party/llama.cpp` is a partial copy, not a submodule: the full llama.cpp tree has paths longer than the Windows limit (`ui/…`), which breaks the submodule checkout on the Windows runners of DuckDB's CI. To change version:

```bash
git clone --depth 1 --branch <tag> https://github.com/ggml-org/llama.cpp /tmp/llama.cpp
```

```bash
python scripts/vendor_llama_cpp.py /tmp/llama.cpp <tag>
```

Then update `DECIDE_LLAMA_BUILD` in `CMakeLists.txt`, rebuild and rerun the parity tests (`test/parity/`).

## Moving to a new DuckDB version

C++ extensions only load in the **exact** DuckDB version they were built for. Every new version, including patch releases such as 2.0.0 → 2.0.1, needs a new decide_amox release:

1. **Submodules:**
   - `git -C duckdb fetch --depth 1 origin refs/tags/vX.Y.Z`, then `git -C duckdb checkout FETCH_HEAD`.
   - `extension-ci-tools`: the branch for that version, for example `v2.0-cyanoptera`.
2. **`vX.Y.Z` in:**
   - `scripts/build_windows.ps1` (`DUCKDB_EXPLICIT_VERSION`);
   - `.github/workflows/MainDistributionPipeline.yml` (`duckdb_version`);
   - the CLI download links in `README.md`, `docs/OFFLINE.md` and `docs/INSTALL_RELEASE.md`, and in their Spanish versions (`README.es.md`, `docs/es/`).
3. **Extension version:** bump `EXTENSION_VERSION` in `extension_config.cmake` and add the entry to `CHANGELOG.md`.
4. **Build and tests:** build locally, run `test/parity/prompt_parity.sql` with the new CLI and wait for a green CI.
5. **Publishing:** publish the Release (see above).

If the extension is in *Community Extensions*, DuckDB rebuilds it by itself for every new version, and these steps are only needed for the GitHub zips.

## Documentation in two languages

Every user document exists in English (`README.md`, `docs/*.md`, `SECURITY.md`) and in Spanish (`README.es.md`, `docs/es/*.md`, `SECURITY.es.md`). When you change one, change the other in the same commit. `docs/DESIGN.md`, `eval/RESULTS.md` and `CHANGELOG.md` exist in a single version.
