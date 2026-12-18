# FIFA World Cup 2026 — Advanced Football Analytics

Proyecto de ingeniería de datos y análisis deportivo que integra un pipeline ETL End-to-End, almacenamiento relacional, inteligencia artificial y visualización interactiva.

## Objetivo

Automatizar la extracción, limpieza, estructuración, almacenamiento y análisis de un dataset futbolístico obtenido de Kaggle, para generar un dashboard HTML que facilite la exploración de jugadores, selecciones, partidos y estadísticas de rendimiento.

## Arquitectura

```mermaid
flowchart TD
    A[Kaggle API] --> B[01 - Extracción]
    B --> C[02 - Limpieza y transformación]
    C --> D[03 - Carga en SQL Server]
    D --> E[04 - Indicadores y JSON]
    E --> F[Gemini AI - Interpretación]
    E --> G[Plantilla HTML]
    F --> G
    G --> H[Dashboard actualizado]
    H --> I[GitHub Pages]
```

El notebook `00_ejecutar_etl_completo.ipynb` coordina las etapas en orden. GitHub Pages publica la salida HTML estática; el ETL y la conexión con SQL Server se ejecutan en el entorno local.

## Tecnologías

- Python y Jupyter Notebook en Visual Studio Code.
- KaggleHub para descargar el dataset mediante API.
- Pandas y PyArrow para procesamiento de datos y archivos Parquet.
- SQL Server 2019 Developer, SQLAlchemy y pyodbc para almacenamiento relacional.
- Google Gen AI SDK y Gemini API para interpretar indicadores.
- HTML5, CSS3 y JavaScript para el dashboard.
- Git y GitHub Pages para control de versiones y despliegue.

## Estructura del proyecto

```text
proyecto_kaggle_etl/
├── data_raw/                            # Datos originales generados por extracción
├── data_clean/                          # Datos procesados y dashboard_data.json
├── notebooks/
│   ├── 00_ejecutar_etl_completo.ipynb    # Orquestador
│   ├── 01_extraccion_kaggle.ipynb
│   ├── 02_limpieza_y_division_tablas.ipynb
│   ├── 03_carga_sql_server.ipynb
│   └── 04_generar_dashboard_gemini.ipynb
├── dashboard_mundial2026_pro.html       # Plantilla reutilizable
├── dashboard_mundial2026.html           # Dashboard generado
├── docs/
│   └── index.html                      # Salida para GitHub Pages
└── README.md
```

La carpeta `docs/` contiene la salida estática preparada para el despliegue; se actualiza automáticamente al completar el orquestador. Los datos y las salidas se generan durante el proceso; no es necesario versionar archivos intermedios voluminosos.

## Preparación del entorno (Windows)

1. Instalar Python, Visual Studio Code con las extensiones Python y Jupyter, SQL Server y ODBC Driver 18 (o 17) for SQL Server.
2. Crear y activar un entorno virtual desde la carpeta del proyecto:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   ```

   Estas son las dependencias principales identificadas. Seleccionar el intérprete del entorno virtual como kernel de los notebooks; instalar cualquier dependencia adicional que requieran las celdas.

3. Configurar las credenciales de Kaggle en el entorno local y la clave de Gemini mediante la variable de entorno `GEMINI_API_KEY`. No escribir secretos en el código ni en archivos que se suban a GitHub.
4. Crear o disponer de la base de datos `Mundial2026` en SQL Server y comprobar la conexión con autenticación de Windows. Por defecto se usa el servidor original LAPTOP-LK0N1IKA. Para otro equipo, definir las variables de entorno SQL_SERVER y, si corresponde, SQL_DATABASE antes de iniciar VS Code. El driver ODBC 18 o 17 se detecta automáticamente.
5. Revisar en el notebook 01 el identificador exacto del dataset de Kaggle. En la instalación original se utiliza la caché `D:\kaggle_cache`. Si no existe D:, la caché usa una carpeta del usuario. El orquestador resuelve la ubicación de los notebooks automáticamente.

## Ejecución automatizada

Abrir `notebooks/00_ejecutar_etl_completo.ipynb`, seleccionar el kernel del entorno virtual y ejecutar todas sus celdas.

| Etapa | Proceso | Salida |
|---|---|---|
| 01 | Extracción desde Kaggle API | Dataset crudo en `data_raw/` |
| 02 | Limpieza, normalización y división en tablas | Archivos procesados en `data_clean/` |
| 03 | Carga relacional | Base de datos `Mundial2026` |
| 04 | Cálculo de indicadores, JSON e interpretación con Gemini | Dashboard HTML actualizado |
| Publicación | Preparar la salida estática y desplegarla | `docs/index.html` |

La ejecución completa depende de la conexión a internet, Kaggle y SQL Server. El análisis con Gemini puede no estar disponible temporalmente; la plantilla permite generar la visualización con los datos calculados por Python sin depender de que la IA vuelva a producir el código HTML.

## Modelo de datos

| Tabla | Descripción |
|---|---|
| `dbo.dim_jugadores` | Datos de identificación, selección, posición y características del jugador. |
| `dbo.dim_partidos` | Partido, fecha, fase, equipo, rival, sede y resultado. |
| `dbo.fact_rendimiento_partido` | Métricas técnicas, ofensivas, defensivas y físicas por jugador y partido. |
| `dbo.resumen_torneo_jugador` | Estadísticas acumuladas por jugador. |

La carga reemplaza las cuatro tablas de este proyecto (no utilizar en una base con datos que deban conservarse). Las claves y relaciones se comprueban por código; no se crean restricciones físicas PK/FK en SQL Server. Relaciones lógicas: `player_id` conecta el jugador con el rendimiento y el resumen; `match_id` identifica el encuentro. En la dimensión de partidos la granularidad es `match_id + team` (una fila por equipo y encuentro); para contar partidos se usa el identificador único, evitando duplicaciones.

## Control de calidad

En la ejecución de validación reportada se obtuvo:

| Indicador | Resultado |
|---|---:|
| Jugadores únicos | 1,248 |
| Selecciones registradas | 48 |
| Registros de partidos por equipo | 2,100 |
| Partidos únicos | 1,050 |
| Registros de rendimiento individual | 54,600 |
| Duplicados según las claves comprobadas | 0 |
| Registros de rendimiento sin jugador o partido asociado | 0 |
| Valores nulos en las cuatro tablas principales | 0 |

Los conteos pueden variar si se actualiza la fuente. Las comprobaciones de calidad no certifican que los datos sean resultados oficiales.

## Dashboard y análisis de negocio

El dashboard organiza los indicadores en cinco módulos:

- Resumen general: jugadores, selecciones, encuentros, goles, asistencias y otras métricas.
- Jugadores: rankings, filtros y comparación según los registros disponibles.
- Selecciones: goles a favor, goles en contra, diferencia de goles y partidos registrados.
- Rendimiento físico: velocidad, distancia y resistencia según los datos disponibles.
- Torneo y fases: distribución de encuentros y posiciones.

El proyecto facilita la exploración de talento deportivo (scouting), la comparación de selecciones y la identificación de patrones de rendimiento. Python calcula los indicadores y Gemini redacta interpretaciones basadas en la información procesada; estas interpretaciones deben revisarse antes de utilizarlas para tomar decisiones.

## Despliegue en GitHub Pages

1. Ejecutar el notebook consolidado y verificar que el HTML generado incorpora el JSON completo.
2. Verificar `docs/index.html`, actualizado automáticamente por el notebook 00 tras validar que el JSON coincide con el HTML.
3. Subir el proyecto a un repositorio de GitHub, excluyendo credenciales y entornos virtuales.
4. Configurar GitHub Pages para publicar la rama `main` desde la carpeta `/docs`.
5. Comprobar la navegación, filtros, gráficos y valores en la URL pública. Cada actualización requiere publicar la nueva salida HTML en el repositorio.

**Enlace del dashboard:** pendiente de incorporar tras verificar el despliegue.

## Seguridad y reproducibilidad

- No publicar `.venv/`, `.env`, `kaggle.json`, tokens, claves o contraseñas.
- Revisar las salidas guardadas de los notebooks para evitar exposición de credenciales.
- Mantener separadas la plantilla del dashboard y la salida generada.
- Verificar la licencia del dataset antes de redistribuir los datos o publicarlos en Internet.

## Fuente y alcance de los datos

Fuente: dataset de rendimiento de jugadores del Mundial FIFA 2026, descargado desde Kaggle mediante API. Dataset: https://www.kaggle.com/datasets/rauffauzanrambe/fifa-world-cup-2026-player-performance-dataset. Verificar sus condiciones de licencia antes de publicar.

**Nota metodológica:** los 1,050 encuentros y las múltiples finales del dataset no corresponden al calendario oficial del Mundial FIFA 2026. Este proyecto analiza el dataset suministrado con fines académicos y analíticos; no presenta sus cifras como resultados oficiales.

## Entregables académicos

- Proyecto reproducible con notebooks ETL (ZIP o repositorio GitHub).
- Dashboard HTML publicado en GitHub Pages.
- Informe técnico desde la perspectiva de Data Engineering.
- Presentación de negocio desde la perspectiva de Business Analytics.

## Revisión de entrega

Se retiraron las celdas de prueba de Gemini posteriores al paso final, se agregaron las dependencias y se automatizó la preparación de GitHub Pages. Esta versión se revisó estáticamente y conserva la salida HTML/JSON suministrada. El pipeline modificado debe ejecutarse en el equipo con acceso a Kaggle, SQL Server y, opcionalmente, Gemini. La publicación en GitHub Pages aún está pendiente.
