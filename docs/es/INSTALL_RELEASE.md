# decide_amox: instalación rápida (Windows)

1. **DuckDB:** instala el DuckDB CLI **2.0.1** desde https://github.com/duckdb/duckdb/releases/tag/v2.0.1. Otras versiones no cargan esta extensión.
2. **Solo en el zip `cuda12`:** deja `cublas64_12.dll` y `cublasLt64_12.dll` en la misma carpeta que `decide_amox.duckdb_extension`; la extensión las busca ahí. Si haces `INSTALL` del archivo, copia también las DLL a la carpeta donde DuckDB la instala (`%USERPROFILE%\.duckdb\extensions\v2.0.1\windows_amd64\`). Necesitas el driver de NVIDIA actualizado; no hace falta el CUDA Toolkit.
3. **Carga la extensión:**
   ```
   duckdb -unsigned
   LOAD 'C:/ruta/a/esta/carpeta/decide_amox.duckdb_extension';
   SELECT amox_version();
   ```
   En el zip `cuda12`, `amox_version()` debe listar `CUDA`.
4. **Clasifica:**
   ```
   SELECT amox_yes_no('Pierde 15 kilos en 7 días', '¿Este anuncio promete resultados milagrosos?');
   ```
   La primera consulta descarga el modelo `onejev-4b` (2.7 GB). Para usar modelos copiados a mano, sin internet, ve a https://github.com/DSandovalFlavio/desision_model_extension_duckdb/blob/HEAD/docs/es/OFFLINE.md

Versión en inglés: `README.md` en este zip. Documentación completa: https://github.com/DSandovalFlavio/desision_model_extension_duckdb
