La arquitectura de Analyticraft se divide conceptualmente en dos experiencias para abarcar todo el ciclo de vida del Business Intelligence[cite: 1].

## 1. Analyticraft Studio (Modo Edición)
Esta es la aplicación de escritorio principal, diseñada para el analista, *controller* o contador de la PyME[cite: 1].
* **Interfaz:** Inspirada en Power BI pero drásticamente simplificada[cite: 1].
* **Layout Técnico:**
  * **Izquierda:** Panel de gestión de campos, modelos y tablas[cite: 1].
  * **Centro:** Lienzo interactivo en formato de cuadrícula (*grid*) para soltar y posicionar gráficos[cite: 1].
  * **Derecha:** Panel inspector para modificar propiedades visuales y reglas de agregación[cite: 1].
  * **Global:** Sistema de filtros cruzados y slicers[cite: 1].

## 2. El "Viewer" (El Entregable Compilado)
Aquí es donde ocurre la magia técnica de nuestra propuesta de "Cero Fricción"[cite: 1]. Está diseñado para el director o manager que solo quiere consumir la información[cite: 1].
* **El Proceso:** Al presionar un botón en el Studio, el compilador empaqueta el diseño, las consultas SQL generadas, los datos y una versión ligera del motor en memoria[cite: 1].
* **El Output:** Un único archivo `.html` autocontenido[cite: 1].
* **El Beneficio Final:** El directivo abre ese archivo en Chrome/Edge/Firefox y obtiene un dashboard interactivo, con filtros cruzados y selección de rangos 100% funcional[cite: 1]. No hay instalación, no hay logins, y no requiere conexión a internet[cite: 1].