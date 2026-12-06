# Publicar en DuckDB Community Extensions

[English](../PUBLISHING.md) · **Español**

Con la extensión publicada ahí, cualquiera la instala **firmada por DuckDB**, sin `-unsigned`:

```sql
INSTALL decide_amox FROM community;
LOAD decide_amox;
```

**Limitación:** el CI de DuckDB no tiene CUDA, así que la versión de *community* usa **CPU** en Windows y Linux y **Metal** en macOS. Para GPU NVIDIA sigue haciendo falta el zip `cuda12` de los releases de este repo.

## Pasos

1. **CI en verde:** el workflow *Main Extension Distribution Pipeline* debe pasar en el commit que se va a publicar. Usa el mismo pipeline que el CI de DuckDB.
2. **Fork** de [duckdb/community-extensions](https://github.com/duckdb/community-extensions) y un archivo `extensions/decide_amox/description.yml`.

   El descriptor está en este repositorio, en [`community/description.yml`](../../community/description.yml): cópialo tal cual, con `repo.ref` apuntando al commit publicado.

3. **PR** a `duckdb/community-extensions`. Su CI compila y prueba en todas las plataformas no excluidas. Cuando lo aprueban, la extensión queda publicada y firmada.
4. **Actualizaciones:** cambia `repo.ref` (y `version`) en un PR nuevo. Con cada versión nueva de DuckDB, ellos recompilan la extensión automáticamente si sigue siendo compatible. Para preparar una versión futura de DuckDB, ver su [UPDATING.md](https://github.com/duckdb/community-extensions/blob/main/UPDATING.md).

## Antes de enviar el PR

- [ ] CI en verde en el `ref` elegido.
- [ ] `test/sql/*.test` pasan en el CI y no descargan modelos.
- [ ] Ningún nombre de función choca con extensiones existentes; el prefijo `amox_` lo evita.
- [ ] README y `docs/` actualizados con la versión.
