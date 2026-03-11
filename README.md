# Challenge 2 - Análisis de Evasión de Clientes - Telecom X

## Descripción
Este proyecto analiza los datos de clientes de Telecom X para identificar
los factores que llevan a la evasión (Churn) y proponer estrategias
para reducir la pérdida de clientes.

## Estructura del proyecto
- TelecomX_LATAM.ipynb → Notebook principal con todo el análisis
- README.md → Documentación del proyecto

## Tecnologías utilizadas
- Python
- Pandas
- Matplotlib
- Google Colab

## Dependencias
No es necesario instalar ninguna librería adicional.
Pandas y Matplotlib ya están disponibles en Google Colab.

## Cómo ejecutar el proyecto
1. Abrir Google Colab (colab.research.google.com)
2. Subir el archivo TelecomX_LATAM.ipynb
3. Ejecutar las celdas en orden de arriba hacia abajo
4. Los datos se cargan automáticamente desde la API de GitHub

## Etapas del análisis
- Extracción: carga de datos desde API en formato JSON
- Transformación: limpieza y expansión de columnas anidadas
- Análisis: visualizaciones y análisis exploratorio de datos
- Informe final: conclusiones y recomendaciones

## Principales hallazgos
- 26.5% de los clientes cancelaron el servicio
- Los contratos mes a mes tienen mayor tasa de evasión
- Los clientes nuevos son los más propensos a cancelar
- La fibra óptica presenta mayor tasa de evasión que DSL

## Recomendaciones
- Incentivar contratos anuales o de dos años
- Crear programas de retención para clientes nuevos
- Revisar precios del servicio de fibra óptica
