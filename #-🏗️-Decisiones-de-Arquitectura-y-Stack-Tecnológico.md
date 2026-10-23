Para cumplir nuestra promesa de velocidad, portabilidad y bajo consumo de recursos, hemos diseñado una arquitectura híbrida que separa el procesamiento pesado de la interfaz gráfica[cite: 1].

## 1. Capa de Escritorio (El Shell)
**Tecnología:** Tauri (Rust + Frontend Web)[cite: 1].
* **¿Por qué?:** Tauri nos permite compilar ejecutables nativos (`.exe`, `.app`, etc.) extremadamente ligeros (pesan pocos megabytes)[cite: 1]. A diferencia de Electron, Tauri no empaqueta Chromium, sino que usa el WebView nativo del SO, consumiendo poquísima RAM en el arranque[cite: 1]. Delegamos las operaciones de sistema (I/O) al núcleo escrito en Rust[cite: 1].

## 2. Motor de Datos y Analítica (El Core)
**Tecnología:** DuckDB (integrado vía bindings en Rust)[cite: 1].
* **¿Por qué?:** DuckDB funciona como el "SQLite para analítica"[cite: 1]. En lugar de requerir que el usuario levante un servidor de base de datos relacional (PostgreSQL, MySQL), DuckDB corre en proceso y ejecuta consultas vectorizadas, multihilo y ultrarrápidas directamente sobre archivos locales[cite: 1]. Soporta cargas analíticas pesadas sin devorar la memoria RAM[cite: 1].

## 3. Interfaz Gráfica (El Frontend)
**Tecnología:** TypeScript + Framework Moderno (Svelte o React) + Apache ECharts[cite: 1].
* **¿Por qué?:** Necesitamos una UI reactiva e impecable. TypeScript asegura tipado estricto en nuestra lógica de estado, mientras que Apache ECharts está optimizado para renderizar miles de puntos de datos de forma fluida a nivel local[cite: 1].