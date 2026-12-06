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
2. **Fork** [duckdb/community-extensions](https://github.com/duckdb/community-extensions) and add a file `extensions/decide_amox/description.yml`.

   The descriptor is kept in this repository as [`community/description.yml`](../community/description.yml): copy it as is, with `repo.ref` set to the published commit.

3. **PR** to `duckdb/community-extensions`. Their CI builds and tests on every platform not excluded. Once approved, the extension is published and signed.
4. **Updates:** change `repo.ref` (and `version`) in a new PR. With every new DuckDB version they rebuild the extension automatically if it is still compatible. To prepare for a future DuckDB version, see their [UPDATING.md](https://github.com/duckdb/community-extensions/blob/main/UPDATING.md).

## Before sending the PR

- [ ] Green CI on the chosen `ref`.
- [ ] `test/sql/*.test` pass in the CI and do not download models.
- [ ] No function name clashes with existing extensions; the `amox_` prefix avoids that.
- [ ] README and `docs/` (both languages) updated for the version.
