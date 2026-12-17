# Datos

Los datos no se versionan en este repositorio. Se obtienen desde Canvas del curso INF3862
(archivo `datos_proyecto_INF3862.zip`) y se descomprimen en esta carpeta:

```
datos/
└── datos_proyecto_INF3862/
    ├── LEEME.md
    ├── foodcom/
    │   ├── recipes.parquet     522.517 recetas (179 MB)
    │   └── reviews.parquet     1.401.982 reseñas (174 MB)
    └── wearable/
        ├── LEEME.md            diccionario de datos del wearable
        ├── dispositivos.csv    315 relojes de 300 usuarios
        ├── comidas.csv         22.106 comidas registradas
        ├── sesiones.jsonl      4.840 sesiones
        └── mediciones/         1.449 archivos AAAA-MM-DD/HH.jsonl.gz (115 MB, 15.540.132 lecturas)
```

Fuente de Food.com: [Food.com – Recipes and Reviews](https://www.kaggle.com/datasets/irkaal/foodcom-recipes-and-reviews)
(Kaggle, licencia CC0). Los datos del wearable son sintéticos y fueron creados por el equipo docente.

Si los datos ya están en otra carpeta, basta un enlace simbólico
(`ln -s /ruta/a/datos_proyecto_INF3862 datos/datos_proyecto_INF3862`) o la variable de entorno
`INF3862_DATOS=/ruta/a/datos_proyecto_INF3862` al ejecutar el notebook.

## Muestra para la E2 y la E3

Los notebooks [`entregas/E2/src/pipeline_E2.ipynb`](../entregas/E2/src/pipeline_E2.ipynb) y
[`entregas/E3/src/pipeline_E3.ipynb`](../entregas/E3/src/pipeline_E3.ipynb) seleccionan la muestra por sí
mismos, con el mismo criterio; no hay que preparar archivos aparte.

- **Criterio:** usuarios con `md5(AuthorId) mod 3 = 0`, con **todos** sus relojes y los **61 días**
  completos. Resultan 98 usuarios y 103 relojes (de 300 y 315). Se muestrea por usuario y no por semanas
  porque el objetivo necesita la serie diaria completa de cada usuario (ventanas de 7 días y día siguiente)
  y así se conservan los cambios de reloj.
- **Reproducible:** el criterio es determinista (no depende de semillas ni de la versión de DuckDB).
- **Datos completos:** con `INF3862_MUESTRA=todos` se procesan los 300 usuarios.
- **Salidas:** `datos/lakehouse/` (no versionado), con `bronze/`, `silver/` y `gold/` en Parquet.
