Para evitar la sobreingeniería (especialmente en nuestra fase MVP), hemos definido un pipeline de datos estricto y predecible[cite: 1].

### 1. Ingesta de Datos (El MVP)
Por ahora, la única fuente de entrada soportada son archivos **CSV individuales**[cite: 1]. Se descartan intencionalmente formatos complejos como XML o XLSX en esta etapa[cite: 1]. Esto simplifica el parser y permite a los usuarios exportar desde sus hojas de cálculo hacia CSVs limpios[cite: 1].

### 2. Relaciones y Modelo de Estrella
Los archivos CSV se ingieren como tablas independientes dentro de la memoria de DuckDB[cite: 1]. Las relaciones lógicas (llaves foráneas / *JOINs*) se modelan de forma virtual en la memoria de la aplicación[cite: 1].
* **Regla de Oro:** **Inmutabilidad en disco**. Tratamos los archivos fuente como "solo lectura" para evitar corrupción o errores de sincronización; los archivos originales jamás se modifican[cite: 1].

### 3. Mecanismo de "Hot Swap" (Reemplazo en Caliente)
Dado que los datos son inmutables para nosotros, si el usuario actualiza su CSV en el disco, la aplicación detectará el cambio e implementará un *Hot Swap*[cite: 1]. Esto significa que se actualiza la tabla en la memoria de DuckDB sin romper el diseño visual del dashboard ni las relaciones preestablecidas[cite: 1].

### 4. Consultas y Agregaciones (SQL estándar)
En lugar de forzar a los usuarios (y a nosotros mismos) a aprender o mantener un lenguaje complejo de modelado de datos (como DAX), delegamos todo el peso analítico al **SQL estándar** soportado nativamente por DuckDB[cite: 1]. Esto permite realizar agregaciones complejas y crear columnas derivadas usando un lenguaje universal y ultra optimizado[cite: 1].