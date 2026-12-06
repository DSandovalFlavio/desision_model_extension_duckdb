# Publishing to DuckDB Community Extensions

**English** · [Español](es/PUBLISHING.md)

Once the extension is published there, anyone can install it **signed by DuckDB**, without `-unsigned`:

```sql
INSTALL decide_amox FROM community;
LOAD decide_amox;
```

**Limitation:** DuckDB's CI has no CUDA, so the *community* build uses the **CPU** on Windows and Linux and **Metal** on macOS. NVIDIA GPUs still need the `cuda12` zip from this repository's releases.

## Steps

1. **Green CI:** the *Main Extension Distribution Pipeline* workflow must pass on the commit being published. It uses the same pipeline as DuckDB's CI.
2. **Fork** [duckdb/community-extensions](https://github.com/duckdb/community-extensions) and add a file `extensions/decide_amox/description.yml`. Draft:

```yaml
extension:
  name: decide_amox
  description: Classify text in SQL with local OneJev1.6 decision models (0.8B/4B/9B) through llama.cpp - choices, yes/no probabilities and a DECIDE clause, no external API
  version: '0.1.1'
  language: C++
  build: cmake
  license: MIT
  excluded_platforms: "wasm_mvp;wasm_eh;wasm_threads;windows_amd64_mingw;linux_amd64_musl;osx_amd64"
  maintainers:
    - DSandovalFlavio

repo:
  github: DSandovalFlavio/desision_model_extension_duckdb
  ref: <commit with a green CI>

docs:
  hello_world: |
    INSTALL decide_amox FROM community;
    LOAD decide_amox;
    -- The default model (OneJev1.6-4B, 2.7 GB, Apache-2.0) is downloaded from Hugging Face on first use.
    SELECT amox_yes_no('Lose 15 kg in 7 days with this miracle pill',
                       'Does this ad make misleading health claims?') AS p_yes;
    SELECT * FROM (VALUES ('I love it'), ('Broken on arrival')) t(review) DECIDE (
        CHOOSE 'What is the sentiment?' AMONG (positive, negative, neutral) AS sentiment
        GIVEN review);
  extended_description: |
    decide_amox runs Jev-style "System One" decision models locally: one forward pass per decision returns a
    probability for every option, without generating text. It ships the OneJev1.6 family (Apache-2.0) in three
    sizes, downloaded from Hugging Face on first use and verified by SHA-256. Rows are batched across sequences,
    deduplicated and cached. Builds from community extensions run on CPU (Metal on macOS); a CUDA build for
    Windows is published in the GitHub releases.
```

3. **PR** to `duckdb/community-extensions`. Their CI builds and tests on every platform not excluded. Once approved, the extension is published and signed.
4. **Updates:** change `repo.ref` (and `version`) in a new PR. With every new DuckDB version they rebuild the extension automatically if it is still compatible. To prepare for a future DuckDB version, see their [UPDATING.md](https://github.com/duckdb/community-extensions/blob/main/UPDATING.md).

## Before sending the PR

- [ ] Green CI on the chosen `ref`.
- [ ] `test/sql/*.test` pass in the CI and do not download models.
- [ ] No function name clashes with existing extensions; the `amox_` prefix avoids that.
- [ ] README and `docs/` (both languages) updated for the version.
