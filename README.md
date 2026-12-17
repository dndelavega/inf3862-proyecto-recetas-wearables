# Predicción del nivel de actividad física diaria

Proyecto individual del curso **INF3862 – Plataformas Big Data para Data Science**
(Magíster en Inteligencia Artificial, Pontificia Universidad Católica de Chile, cuarto bimestre 2026).

**Autor:** Diego De la Vega

## Caso de uso

Una aplicación de recetas basada en Food.com se integra con relojes inteligentes. El objetivo
de este proyecto es diseñar la plataforma de datos que permite **predecir los pasos que dará
cada usuario el día siguiente**, usando solo información recibida antes del inicio de ese día.
Si la predicción queda bajo la meta personal del usuario, la aplicación le envía un recordatorio
matinal con una actividad o receta sugerida.

El caso combina los datos del wearable (mediciones, sesiones y relojes) con las comidas
registradas y el catálogo de recetas de Food.com.

## Entregables

| Entrega | Fecha | Contenido | Archivos |
|---|---|---|---|
| E1 · Diseño de datos | 16-11-2026 | Objetivo, fuentes, modelos OLTP/OLAP, consultas y arquitectura inicial | [`entregas/E1/informe.pdf`](entregas/E1/informe.pdf), fuente LaTeX en [`entregas/E1/anexos/`](entregas/E1/anexos/) |
| E2 · Ingesta y procesamiento | 30-11-2026 | Pipeline ELT bronze/silver/gold en DuckDB, reglas de calidad, medición CSV vs. Parquet y análisis de escala | [`entregas/E2/informe.pdf`](entregas/E2/informe.pdf), notebook [`entregas/E2/src/pipeline_E2.ipynb`](entregas/E2/src/pipeline_E2.ipynb), anexos en [`entregas/E2/anexos/`](entregas/E2/anexos/) |
| E3 · Datos para ML y arquitectura final | 16-12-2026 | Reglas C4 y R3, cuarentena persistida, tabla de modelamiento con embargo de 5 días y etiquetas maduras, modelo base contra referencias triviales, arquitectura final con plataformas concretas, costos y gobierno | [`entregas/E3/informe.pdf`](entregas/E3/informe.pdf), notebook [`entregas/E3/src/pipeline_E3.ipynb`](entregas/E3/src/pipeline_E3.ipynb), anexos en [`entregas/E3/anexos/`](entregas/E3/anexos/) |

- Registro de decisiones: [`decisiones.md`](decisiones.md)
- Cómo obtener los datos: [`datos/README.md`](datos/README.md)

## Estructura

```
.
├── README.md
├── pyproject.toml       dependencias del proyecto (uv)
├── uv.lock              versiones exactas para reproducir el entorno
├── decisiones.md
├── datos/
│   └── README.md        instrucciones para obtener los datos y la muestra (no se versionan)
└── entregas/
    ├── E1/
    │   ├── informe.pdf
    │   └── anexos/      fuente LaTeX del informe y script de inventario de datos
    ├── E2/
    │   ├── informe.pdf
    │   ├── src/
    │   │   └── pipeline_E2.ipynb    notebook ejecutable (muestra de ~100 usuarios)
    │   └── anexos/
    │       ├── Entrega2_INF3862.tex      fuente LaTeX del informe
    │       ├── pipeline_E2_todos.ipynb   misma ejecución con los 300 usuarios
    │       ├── metricas_E2_*.json        cifras citadas en el informe
    │       └── cobertura_*.png           gráfico de cobertura (final vs. al corte)
    └── E3/
        ├── informe.pdf
        ├── src/
        │   └── pipeline_E3.ipynb    pipeline de la E2 + tabla de modelamiento y modelo base
        └── anexos/
            ├── Entrega3_INF3862.tex      fuente LaTeX del informe
            ├── pipeline_E3_todos.ipynb   misma ejecución con los 300 usuarios
            ├── metricas_E3_*.json        cifras citadas en el informe
            ├── manifiesto_E3_*.json      SHA-256 de las fuentes, del SQL y de la tabla de modelamiento
            └── modelo_*.png              evaluación del modelo contra las referencias triviales
```

## Ejecutar el pipeline de la E3

El notebook de la E3 es el de la E2 más la regla de calidad C4, la tabla de modelamiento, el modelo
base y la ficha de versión del dataset. Reconstruye el lakehouse completo desde cero:

```bash
uv sync --locked
uv run jupyter nbconvert --to notebook --execute --inplace entregas/E3/src/pipeline_E3.ipynb
```

Tarda poco más de un minuto sobre la muestra. Importa ejecutarlo **a través de `uv run`**: así el notebook
corre con el kernel del entorno bloqueado y no con otro intérprete que esté instalado en la máquina. El
manifiesto que deja en `entregas/E3/anexos/` registra las versiones con las que corrió, de modo que la
diferencia se nota si ocurre.

Con `INF3862_MUESTRA=todos` procesa los 300 usuarios, que son las cifras citadas en el informe:

```bash
INF3862_MUESTRA=todos uv run jupyter nbconvert --to notebook --execute entregas/E3/src/pipeline_E3.ipynb --output pipeline_E3_todos.ipynb --output-dir entregas/E3/anexos
```

## Ejecutar el pipeline de la E2

Requiere [uv](https://docs.astral.sh/uv/) (`brew install uv` o `pip install uv`) y los datos en
`datos/datos_proyecto_INF3862/` (ver [`datos/README.md`](datos/README.md)). Desde la raíz del repositorio:

```bash
uv sync --locked
uv run jupyter nbconvert --to notebook --execute --inplace entregas/E2/src/pipeline_E2.ipynb
```

o, para recorrerlo celda a celda, `uv run jupyter lab entregas/E2/src/pipeline_E2.ipynb`.
La ejecución completa tarda unos 2 minutos sobre la muestra y genera el lakehouse local en
`datos/lakehouse/` (bronze, silver y gold en Parquet), que se borra y reconstruye en cada ejecución.
Con `INF3862_MUESTRA=todos` se procesan los 300 usuarios:

```bash
INF3862_MUESTRA=todos uv run jupyter nbconvert --to notebook --execute entregas/E2/src/pipeline_E2.ipynb --output pipeline_E2_todos.ipynb --output-dir entregas/E2/anexos
```

## Reproducir las cifras de datos de la E1

Todas las cifras de volumen y calidad de datos del informe salen de
[`entregas/E1/anexos/inventario_datos.py`](entregas/E1/anexos/inventario_datos.py),
que requiere `duckdb` (incluido en el entorno de uv):

```bash
uv run python entregas/E1/anexos/inventario_datos.py datos/datos_proyecto_INF3862
```

## Compilar los informes

Cada informe se compila con pdfLaTeX desde la carpeta `anexos/` de su entrega:

```bash
pdflatex Entrega1_INF3862.tex && pdflatex Entrega1_INF3862.tex
pdflatex Entrega2_INF3862.tex && pdflatex Entrega2_INF3862.tex
pdflatex Entrega3_INF3862.tex && pdflatex Entrega3_INF3862.tex
```
