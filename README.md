# Ecobici_DS

Repositorio para ciencia de datos de Ecobici: exploración de datos, ingeniería de características y desarrollo de modelos de Machine Learning.

## Estructura del Repositorio

```text
├── data/
│   ├── raw/            <- Datos originales de Ecobici sin modificar (ignorados en Git).
│   └── processed/      <- Datos limpios y transformados listos para modelado.
├── models/             <- Modelos entrenados y serializados (.pkl, .joblib, .h5).
├── notebooks/          <- Jupyter Notebooks para análisis exploratorio (EDA) y experimentos.
├── reports/
│   └── figures/        <- Gráficas, mapas y visualizaciones generadas para reportes.
├── src/                <- Código fuente modularizado en Python.
│   ├── __init__.py     <- Convierte src en un paquete importable.
│   ├── data/           <- Scripts para descarga, limpieza y carga de datos.
│   ├── features/       <- Scripts para ingeniería de características.
│   └── models/         <- Scripts para entrenamiento, evaluación y predicción.
├── .gitignore          <- Archivos y carpetas excluidos del control de versiones.
├── LICENSE             <- Licencia del proyecto (MIT).
├── README.md           <- Documentación general del proyecto.
└── requirements.txt    <- Dependencias y librerías de Python del proyecto.
