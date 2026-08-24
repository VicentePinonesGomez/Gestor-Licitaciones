# Gestor de Licitaciones

Aplicación de escritorio desarrollada en Python para centralizar, consultar y analizar información de licitaciones públicas mediante una interfaz gráfica.

El sistema integra información obtenida desde la API de Mercado Público, la almacena localmente y proporciona herramientas para su consulta, actualización, análisis y exportación.

## Vista de resultados

![Vista de resultados del Gestor de Licitaciones](resultados.png)

La aplicación permite consultar las licitaciones registradas y aplicar filtros por centro de costos, estado, encargado y rango de fechas. Los resultados obtenidos pueden ser exportados directamente a Excel.

## Estadísticas y análisis

![Estadísticas del Gestor de Licitaciones](estadisticas.png)

El módulo de análisis genera indicadores y visualizaciones a partir de los resultados seleccionados, permitiendo analizar el estado de las licitaciones y los tiempos asociados a distintas etapas del proceso.

## Funcionalidades principales

- Consulta y actualización de licitaciones mediante la API de Mercado Público.
- Almacenamiento y gestión de información mediante SQLite.
- Búsqueda y filtrado por centro de costos, estado, encargado y fechas.
- Visualización de indicadores y gráficos.
- Análisis de tiempos entre distintas etapas de los procesos de licitación.
- Exportación de resultados filtrados a Excel.
- Actualización de registros existentes e incorporación de nuevas licitaciones.
- Manejo de errores y reintentos durante las consultas a la API.

## Tecnologías utilizadas

- **Python** — desarrollo de la aplicación y lógica principal.
- **SQLite** — almacenamiento y gestión local de datos.
- **Pandas** — procesamiento, filtrado y exportación de información.
- **CustomTkinter** — desarrollo de la interfaz gráfica.
- **Matplotlib** — generación de gráficos y visualizaciones.
- **Requests** — comunicación con la API de Mercado Público.

## Flujo general

`API Mercado Público` → `Python` → `SQLite` → `Pandas` → `Interfaz gráfica` → `Análisis / Exportación`

## Sobre el proyecto

El proyecto fue desarrollado como una solución orientada a facilitar la gestión y análisis de información asociada a procesos de licitación, centralizando en una única aplicación tareas de consulta, actualización, filtrado, visualización y exportación de datos.

> **Nota:** Los datos identificativos visibles en las capturas han sido anonimizados.

> **Código fuente:** Este repositorio corresponde a una demostración del proyecto. El código fuente de la aplicación no se encuentra disponible públicamente.
