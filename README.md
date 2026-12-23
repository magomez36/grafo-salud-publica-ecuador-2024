# Grafo de conocimiento de salud pública en Ecuador (2024)

**Grupo 2 · Prácticas bimestrales 1 y 2 · Entregas 1A, 1B, 1C y 2A**  
**Asignatura** · Interoperabilidad y Explotación de Datos en Ecosistemas Heterogéneos

[Consultas y resultados de 2A](#consultas-y-resultados-de-2a) · [Ejecutar las consultas en GraphDB](#ejecutar-las-consultas-en-graphdb) · [Archivos del proyecto](#archivos-del-proyecto)

## Descripción y relación con las ciudades inteligentes

Este proyecto académico integra dos fuentes de datos sanitarios de Ecuador correspondientes a **2024** mediante **RDF, Turtle, SPARQL y GraphDB**. El Instituto Nacional de Estadística y Censos (INEC) aporta los **egresos hospitalarios** y el Ministerio de Salud Pública (MSP) aporta las **atenciones de emergencia**.

El problema abordado es la dispersión de información sanitaria entre instituciones, que dificulta su exploración conjunta. Desde el enfoque de las **ciudades inteligentes**, el grafo permite consultar registros por territorio, diagnóstico y período, como apoyo potencial a futuros análisis de planificación de servicios de salud.

Las fuentes se relacionan por **provincia, cantón, parroquia, mes y categoría diagnóstica CIE-10**. **No se vinculan pacientes ni episodios individuales entre fuentes**, porque los archivos no contienen un identificador común que permita hacerlo de forma verificable.

## Objetivo y entregas

Diseñar, implementar y consultar un grafo de conocimiento que represente los registros sanitarios, sus atributos y las relaciones entre recursos, manteniendo la correspondencia con el modelo entidad-relación (MER) y el esquema RDF. Las consultas SPARQL permiten comparar ambas fuentes y evaluar hasta qué punto el grafo responde a las ocho preguntas de competencia.

| Entrega | Alcance | Estado |
|---|---|---|
| **1A** | Definición del problema, dominio, preguntas de competencia y fuentes | Desarrollada |
| **1B** | Obtención y caracterización de datos, diseño del MER y del esquema RDF | Desarrollada |
| **1C** | Preparación y muestreo, generación de tripletas en R, carga y verificación en GraphDB | Implementada y verificada |
| **2A** | Ocho consultas de competencia y seis de exploración, con evidencias, resultados y evaluación de cobertura | 14 consultas ejecutadas y documentadas |

## Fuentes de datos

| Fuente | Archivo CSV original | Registros examinados | Variables |
|---|---|---:|---:|
| INEC — Egresos hospitalarios | `egresos_hospitalarios_2024.csv` | 1.132.667 | 38 |
| MSP — Atenciones de emergencia | `MSP_Emergencias_2024.csv` | 4.776.012 | 16 |
| **Total** | | **5.908.679** | |

**Fuentes oficiales**

- [INEC — Camas y egresos hospitalarios](https://www.ecuadorencifras.gob.ec/camas-y-egresos-hospitalarios/)
- [INEC — Catálogo de metadatos 2024](https://anda.inec.gob.ec/anda5/index.php/catalog/1151)
- [MSP — Directorio de archivos de 2024](https://almacenamiento.msp.gob.ec/index.php/s/yDCA3vZfSgZZpJk?path=%2F2024)

Los archivos originales, de gran tamaño, **no se publican en este repositorio**. Se documentan sus fuentes oficiales y se incluyen muestras de trabajo. La disponibilidad pública de los datos no supone automáticamente autorización para redistribuirlos. Cualquier publicación de muestras requiere revisar las condiciones de uso y los riesgos de privacidad.

## Preparación y tratamiento de los datos

Los [scripts de procesamiento](scripts/) documentan las cuatro etapas de preparación.

1. **Exploración (`eda_fuentes_salud_2024.py`).** Lectura por bloques de los CSV, inspección de columnas, fechas, valores faltantes, frecuencias y posibles duplicados. Las coincidencias exactas no se eliminaron automáticamente.

2. **Validación (`validacion_cie_territorio_2024.py`).** Extracción y normalización de códigos CIE-10, estandarización de denominaciones geográficas y comprobación de períodos. En los archivos completos se identificaron **1.500 categorías CIE-10 de tres caracteres compartidas**, **24 provincias** y **288 combinaciones provincia-mes por fuente**.

3. **Muestreo (`muestreo_salud_2024.py`).** Selección aleatoria estratificada por provincia y mes, con una cuota mínima de dos registros por estrato y asignación adicional proporcional. Se usó la semilla **`20241121`** y se conservó `numero_fila_origen` para la trazabilidad.

4. **Transformación RDF (`construccion_grafo_salud_2024.R`).** Lectura de las muestras mediante `read.csv2()`, construcción de URI y tripletas con `rdf()` y `rdf_add()`, y exportación a Turtle con `rdf_serialize()`. La lectura posterior con `rdf_parse()` verificó la serialización.

El grafo contiene **5.184 registros sanitarios** distribuidos en dos muestras de igual tamaño, con 2.592 egresos del INEC y 2.592 atenciones del MSP. Ambas cubren las 24 provincias y los 12 meses de 2024 y comparten **216 categorías CIE-10 de tres caracteres**.

> **Alcance de la muestra.** Los recuentos describen los registros seleccionados. Para obtener estimaciones nacionales se deben considerar el diseño muestral y los pesos de cada estrato.

## Modelo y resultados de la implementación

Las **siete clases** definidas en 1B son `Territorio`, `EstablecimientoSalud`, `DiagnosticoCIE10`, `Periodo`, `FuenteDatos`, `AtencionEmergencia` y `EgresoHospitalario`. El esquema define **12 propiedades de relación y 57 propiedades de datos**. Los diagnósticos detallados se vinculan a su categoría CIE-10 de tres caracteres mediante `skos:broader`, como extensión semántica documentada.

| Resultado | Cantidad verificada |
|---|---:|
| Egresos INEC representados | 2.592 |
| Atenciones MSP representadas | 2.592 |
| Recursos con tipo RDF | 8.109 |
| Tripletas de instancias — ABox | 138.227 |
| Tripletas de esquema — TBox | 249 |
| **Tripletas explícitas en GraphDB** | **138.476** |

El equipo verificó estas cantidades mediante la serialización y lectura de los archivos RDF y la ejecución de consultas SPARQL en **GraphDB 11.5.3**. Por ejemplo, un egreso del INEC y una atención del MSP pueden compartir el diagnóstico **`A049`**. Esa coincidencia permite comparar eventos, pero no identifica a una misma persona.

## Estructura del proyecto

La estructura conserva los archivos de 1A, 1B y 1C. En 2A, cada consulta comparte el nombre base de su captura y su archivo de resultados.

```text
grafo-salud-publica-ecuador-2024/
├── README.md
├── datos_muestreados/
│   ├── muestra_inec_2024.csv
│   ├── muestra_msp_2024.csv
│   ├── distribucion_muestras.csv
│   └── resumen_muestreo.json
├── resultados_eda/
│   ├── columnas_inec.csv
│   └── columnas_msp.csv
├── resultados_validacion/
│   ├── resumen_validacion.json
│   ├── cobertura_provincia_mes.csv
│   └── cie3_compartidos_corregidos.csv
├── modelos/
│   ├── Modelo Entidad-Relación (MER).png
│   ├── Modelo Entidad-Relación (MER).drawio
│   ├── Esquema Semantico RDF - Salud Publica.png
│   └── Esquema Semantico RDF - Salud Publica.drawio
├── scripts/
│   ├── eda_fuentes_salud_2024.py
│   ├── validacion_cie_territorio_2024.py
│   ├── muestreo_salud_2024.py
│   └── construccion_grafo_salud_2024.R
├── rdf/
│   ├── esquema_semantico.ttl
│   └── instancias_salud_publica_2024.ttl
├── consultas/
│   ├── 01_total_tripletas.sparql
│   ├── 02_verificacion_clases.sparql
│   ├── 03_exploracion_emergencias.sparql
│   ├── 04_integracion_inec_msp.sparql
│   └── 2A_explotacion_grafo_sparql/
│       ├── 01_preguntas_de_competencia/
│       └── 02_exploracion_y_analisis/
└── evidencias/
    ├── 01_repositorio_graphdb.png
    ├── 02_importacion_turtle.png
    ├── 03_total_tripletas.png
    ├── 04_verificacion_clases.png
    ├── 05_consulta_atenciones.png
    ├── 06_grafo_atencion_msp.png
    ├── 07_consulta_integracion_a049.png
    ├── 08_grafo_egreso_inec.png
    ├── 09_grafo_integracion_a049.png
    ├── 10_grafo_integracion_ampliado.png
    ├── 2A_capturas_graphdb/
    │   ├── 01_preguntas_de_competencia/
    │   └── 02_exploracion_y_analisis/
    └── 2A_resultados_csv/
        ├── 01_preguntas_de_competencia/
        └── 02_exploracion_y_analisis/
```

**Flujo de trabajo**

CSV oficiales → exploración y validación en Python → muestras reproducibles → construcción de instancias en R con `rdflib` → esquema e instancias en Turtle → carga y visualización en GraphDB → consultas SPARQL → capturas y resultados CSV.

Los CSV originales se obtienen desde los portales oficiales indicados en [Fuentes de datos](#fuentes-de-datos).

## Archivos del proyecto

### Datos y resultados de procesamiento

| Recurso | Enlace |
|---|---|
| Muestra INEC | [muestra_inec_2024.csv](datos_muestreados/muestra_inec_2024.csv) |
| Muestra MSP | [muestra_msp_2024.csv](datos_muestreados/muestra_msp_2024.csv) |
| Distribución de las muestras | [distribucion_muestras.csv](datos_muestreados/distribucion_muestras.csv) |
| Resumen del muestreo | [resumen_muestreo.json](datos_muestreados/resumen_muestreo.json) |
| Columnas EDA INEC | [columnas_inec.csv](resultados_eda/columnas_inec.csv) |
| Columnas EDA MSP | [columnas_msp.csv](resultados_eda/columnas_msp.csv) |
| Validación conjunta | [resumen_validacion.json](resultados_validacion/resumen_validacion.json) |
| Cobertura provincia-mes | [cobertura_provincia_mes.csv](resultados_validacion/cobertura_provincia_mes.csv) |
| Diagnósticos compartidos | [cie3_compartidos_corregidos.csv](resultados_validacion/cie3_compartidos_corregidos.csv) |

### Diagramas, Turtle y scripts

| Recurso | Enlace directo |
|---|---|
| MER — imagen | [Modelo entidad-relación (PNG)](modelos/Modelo%20Entidad-Relaci%C3%B3n%20%28MER%29.png) |
| MER — editable | [Modelo entidad-relación (draw.io)](modelos/Modelo%20Entidad-Relaci%C3%B3n%20%28MER%29.drawio) |
| Esquema RDF — imagen | [Esquema semántico (PNG)](modelos/Esquema%20Semantico%20RDF%20-%20Salud%20Publica.png) |
| Esquema RDF — editable | [Esquema semántico (draw.io)](modelos/Esquema%20Semantico%20RDF%20-%20Salud%20Publica.drawio) |
| Esquema RDF — TBox | [esquema_semantico.ttl](rdf/esquema_semantico.ttl) |
| Instancias RDF — ABox | [instancias_salud_publica_2024.ttl](rdf/instancias_salud_publica_2024.ttl) |
| Exploración EDA | [eda_fuentes_salud_2024.py](scripts/eda_fuentes_salud_2024.py) |
| Validación de fuentes | [validacion_cie_territorio_2024.py](scripts/validacion_cie_territorio_2024.py) |
| Muestreo estratificado | [muestreo_salud_2024.py](scripts/muestreo_salud_2024.py) |
| Transformación a RDF | [construccion_grafo_salud_2024.R](scripts/construccion_grafo_salud_2024.R) |

### Consultas SPARQL

Las cuatro consultas de **1C** se ejecutaron en **GraphDB** sobre el repositorio `salud-publica-ecuador-2024` después de importar ambos archivos Turtle. Las dos primeras consultas utilizan `FROM onto:explicit` para contar únicamente tripletas explícitas.

| Consulta | Archivo |
|---|---|
| Número de tripletas explícitas | [01_total_tripletas.sparql](consultas/01_total_tripletas.sparql) |
| Instancias por clase RDF | [02_verificacion_clases.sparql](consultas/02_verificacion_clases.sparql) |
| Atenciones y relaciones diagnósticas/temporales | [03_exploracion_emergencias.sparql](consultas/03_exploracion_emergencias.sparql) |
| Integración entre INEC y MSP mediante `A049` | [04_integracion_inec_msp.sparql](consultas/04_integracion_inec_msp.sparql) |

### Evidencias de GraphDB

| Punto del informe | Captura | Archivo |
|---|---|---|
| 14 — Implementación | Repositorio creado y activo | [01_repositorio_graphdb.png](evidencias/01_repositorio_graphdb.png) |
| 14 — Implementación | Importación de los archivos Turtle | [02_importacion_turtle.png](evidencias/02_importacion_turtle.png) |
| 14 — Implementación | Verificación de 138.476 tripletas | [03_total_tripletas.png](evidencias/03_total_tripletas.png) |
| 14 — Implementación | Verificación de las siete clases | [04_verificacion_clases.png](evidencias/04_verificacion_clases.png) |
| 15 — Exploración | Consulta de atenciones del MSP | [05_consulta_atenciones.png](evidencias/05_consulta_atenciones.png) |
| 15 — Exploración | Grafo de una atención del MSP | [06_grafo_atencion_msp.png](evidencias/06_grafo_atencion_msp.png) |
| 15 — Exploración | Consulta de integración por `A049` | [07_consulta_integracion_a049.png](evidencias/07_consulta_integracion_a049.png) |
| 15 — Exploración | Grafo de un egreso del INEC | [08_grafo_egreso_inec.png](evidencias/08_grafo_egreso_inec.png) |
| 15 — Exploración | Integración visual INEC–MSP por `A049` | [09_grafo_integracion_a049.png](evidencias/09_grafo_integracion_a049.png) |
| 15 — Exploración | Exploración ampliada de relaciones | [10_grafo_integracion_ampliado.png](evidencias/10_grafo_integracion_ampliado.png) |

## Consultas y resultados de 2A

El equipo ejecutó **14 consultas SPARQL** en GraphDB sobre los 5.184 registros de la muestra. Las tablas reúnen los **42 archivos de 2A**. El identificador de cada consulta abre el código, el número de figura abre la captura del apartado 19 y el enlace CSV permite consultar todas las filas del resultado.

### Preguntas de competencia

Las consultas C01–C08 corresponden, en orden, a las preguntas P1–P8. El apartado 20 del informe interpreta los resultados en las figuras 25–32.

| Código SPARQL | Pregunta de competencia | Resultado en la muestra | Captura PNG | Datos |
|---|---|---|---|---|
| [C01](consultas/2A_explotacion_grafo_sparql/01_preguntas_de_competencia/C01_diagnosticos_egresos.sparql) | ¿Qué diez diagnósticos acumulan más egresos? | Suman 459 egresos. El código `O800` encabeza la lista con 70. | [Fig. 11](evidencias/2A_capturas_graphdb/01_preguntas_de_competencia/C01_diagnosticos_egresos.png) | [CSV](evidencias/2A_resultados_csv/01_preguntas_de_competencia/C01_diagnosticos_egresos.csv) |
| [C02](consultas/2A_explotacion_grafo_sparql/01_preguntas_de_competencia/C02_estancia_provincia.sparql) | ¿Qué provincias presentan las estancias medias más largas? | Pastaza registra 4,89 días y Guayas, 4,85. | [Fig. 12](evidencias/2A_capturas_graphdb/01_preguntas_de_competencia/C02_estancia_provincia.png) | [CSV](evidencias/2A_resultados_csv/01_preguntas_de_competencia/C02_estancia_provincia.csv) |
| [C03](consultas/2A_explotacion_grafo_sparql/01_preguntas_de_competencia/C03_neumonia_sexo_edad.sparql) | ¿Cómo se distribuyen los egresos por neumonía según sexo y edad? | De 104 egresos, 56 corresponden a mujeres y 48 a hombres. Los grupos de 1 a 4 años y de 65 o más registran 36 cada uno. | [Fig. 13](evidencias/2A_capturas_graphdb/01_preguntas_de_competencia/C03_neumonia_sexo_edad.png) | [CSV](evidencias/2A_resultados_csv/01_preguntas_de_competencia/C03_neumonia_sexo_edad.csv) |
| [C04](consultas/2A_explotacion_grafo_sparql/01_preguntas_de_competencia/C04_emergencias_establecimientos.sparql) | ¿Qué establecimientos registran más emergencias y en qué cantones se ubican? | Entre los 239 establecimientos, el Centro de Salud Cisne II de Guayaquil encabeza la lista con 46 atenciones. | [Fig. 14](evidencias/2A_capturas_graphdb/01_preguntas_de_competencia/C04_emergencias_establecimientos.png) | [CSV](evidencias/2A_resultados_csv/01_preguntas_de_competencia/C04_emergencias_establecimientos.csv) |
| [C05](consultas/2A_explotacion_grafo_sparql/01_preguntas_de_competencia/C05_comparacion_digestivas.sparql) | ¿Qué provincias concentran emergencias y egresos por enfermedades digestivas? | Guayas, Manabí y Pichincha ocupan los tres primeros puestos en ambos recuentos. En Guayas hubo 17 atenciones y 77 egresos. | [Fig. 15](evidencias/2A_capturas_graphdb/01_preguntas_de_competencia/C05_comparacion_digestivas.png) | [CSV](evidencias/2A_resultados_csv/01_preguntas_de_competencia/C05_comparacion_digestivas.csv) |
| [C06](consultas/2A_explotacion_grafo_sparql/01_preguntas_de_competencia/C06_emergencias_mensuales.sparql) | ¿En qué meses hubo más y menos emergencias? | Mayo registra el máximo con 227 atenciones y diciembre el mínimo con 206. | [Fig. 16](evidencias/2A_capturas_graphdb/01_preguntas_de_competencia/C06_emergencias_mensuales.png) | [CSV](evidencias/2A_resultados_csv/01_preguntas_de_competencia/C06_emergencias_mensuales.csv) |
| [C07](consultas/2A_explotacion_grafo_sparql/01_preguntas_de_competencia/C07_diagnosticos_emergencias_egresos.sparql) | ¿Cuántos egresos corresponden a los diez diagnósticos más frecuentes en emergencias? | Los diez códigos suman 826 atenciones y 98 egresos. El código `N390` registra 89 y 49, respectivamente. | [Fig. 17](evidencias/2A_capturas_graphdb/01_preguntas_de_competencia/C07_diagnosticos_emergencias_egresos.png) | [CSV](evidencias/2A_resultados_csv/01_preguntas_de_competencia/C07_diagnosticos_emergencias_egresos.csv) |
| [C08](consultas/2A_explotacion_grafo_sparql/01_preguntas_de_competencia/C08_comparacion_respiratorias.sparql) | ¿Cómo varían las emergencias y los egresos respiratorios por provincia y mes? | Las 288 combinaciones reúnen 578 atenciones y 188 egresos. En Guayas hubo 8 y 7 en mayo, frente a 13 y 0 en julio. | [Fig. 18](evidencias/2A_capturas_graphdb/01_preguntas_de_competencia/C08_comparacion_respiratorias.png) | [CSV](evidencias/2A_resultados_csv/01_preguntas_de_competencia/C08_comparacion_respiratorias.csv) |

### Exploración y análisis

Las consultas C09–C14 amplían el análisis territorial, hospitalario y diagnóstico. El apartado 21 del informe presenta la justificación y los resultados en las figuras 33–38.

| Código SPARQL | Pregunta de exploración | Resultado en la muestra | Captura PNG | Datos |
|---|---|---|---|---|
| [C09](consultas/2A_explotacion_grafo_sparql/02_exploracion_y_analisis/C09_residencia_atencion.sparql) | ¿Dónde se atendieron emergencias fuera de la provincia de residencia? | Se registraron 57 atenciones en 18 provincias. Guayas recibió 7. | [Fig. 19](evidencias/2A_capturas_graphdb/02_exploracion_y_analisis/C09_residencia_atencion.png) | [CSV](evidencias/2A_resultados_csv/02_exploracion_y_analisis/C09_residencia_atencion.csv) |
| [C10](consultas/2A_explotacion_grafo_sparql/02_exploracion_y_analisis/C10_condicion_diagnostico.sparql) | ¿Cómo se distribuye la condición del diagnóstico? | Predomina «DEFINITIVO INICIAL» con 1.577 registros. Se distinguen 69 casos de «NO APLICA» y 7 sin dato. | [Fig. 20](evidencias/2A_capturas_graphdb/02_exploracion_y_analisis/C10_condicion_diagnostico.png) | [CSV](evidencias/2A_resultados_csv/02_exploracion_y_analisis/C10_condicion_diagnostico.csv) |
| [C11](consultas/2A_explotacion_grafo_sparql/02_exploracion_y_analisis/C11_estancia_especialidad.sparql) | ¿Qué especialidades tienen mayor estancia media entre las que registran al menos 30 egresos? | Neonatología encabeza las 11 especialidades con 6,84 días de media y 56 egresos. | [Fig. 21](evidencias/2A_capturas_graphdb/02_exploracion_y_analisis/C11_estancia_especialidad.png) | [CSV](evidencias/2A_resultados_csv/02_exploracion_y_analisis/C11_estancia_especialidad.csv) |
| [C12](consultas/2A_explotacion_grafo_sparql/02_exploracion_y_analisis/C12_areas_residencia_ubicacion.sparql) | ¿Cómo se combinan el área de residencia y la ubicación del hospital? | De los 450 egresos de residentes rurales, 402 se registraron en hospitales urbanos y 48 en rurales. | [Fig. 22](evidencias/2A_capturas_graphdb/02_exploracion_y_analisis/C12_areas_residencia_ubicacion.png) | [CSV](evidencias/2A_resultados_csv/02_exploracion_y_analisis/C12_areas_residencia_ubicacion.csv) |
| [C13](consultas/2A_explotacion_grafo_sparql/02_exploracion_y_analisis/C13_establecimientos_zona.sparql) | ¿Cómo se distribuyen establecimientos, cantones y atenciones por zona del MSP? | Z05 registra 464 atenciones en 33 cantones. Z03 tiene el mayor número de establecimientos, con 37. | [Fig. 23](evidencias/2A_capturas_graphdb/02_exploracion_y_analisis/C13_establecimientos_zona.png) | [CSV](evidencias/2A_resultados_csv/02_exploracion_y_analisis/C13_establecimientos_zona.csv) |
| [C14](consultas/2A_explotacion_grafo_sparql/02_exploracion_y_analisis/C14_categorias_compartidas.sparql) | ¿Qué categorías CIE-10 registran al menos diez eventos en cada fuente? | Cumplen el criterio 18 categorías. En `K80` hubo 20 atenciones y 123 egresos. | [Fig. 24](evidencias/2A_capturas_graphdb/02_exploracion_y_analisis/C14_categorias_compartidas.png) | [CSV](evidencias/2A_resultados_csv/02_exploracion_y_analisis/C14_categorias_compartidas.csv) |

### Cómo interpretar las comparaciones

- **Territorio y período.** La provincia corresponde al lugar de atención o de ubicación del establecimiento. C09 y C12 también consideran la residencia. En C08 se comparan el mes de atención del MSP y el mes de egreso del INEC.

- **Diagnósticos.** C03 agrupa la neumonía en J12–J18, C05 las enfermedades digestivas en K00–K93 y C08 las respiratorias en J00–J99. C07 compara códigos completos y C14 agrupa por los tres primeros caracteres.

- **Recuentos.** C05, C07, C08 y C14 reúnen los eventos con `UNION` y cuentan cada fuente por separado. En C05 la diferencia se calcula como atenciones menos egresos. En C07 y C08, un cero indica que la muestra carece de coincidencias.

- **Cobertura.** Las ocho preguntas tienen respuesta dentro de la muestra y cobertura parcial a escala nacional. Al contrastar C06 con la [distribución por provincia y mes](datos_muestreados/distribucion_muestras.csv), los datos originales del MSP también alcanzan su máximo en mayo (424.395) y su mínimo en diciembre (376.996). Esta coincidencia no garantiza que las demás distribuciones se conserven.

## Cómo reproducir el proyecto

### Ejecutar las consultas en GraphDB

Para reproducir 2A basta con GraphDB y los dos archivos Turtle publicados en `rdf/`.

1. Crear o seleccionar el repositorio `salud-publica-ecuador-2024` en GraphDB Workbench.

2. En **Import → User data**, cargar [esquema_semantico.ttl](rdf/esquema_semantico.ttl) e [instancias_salud_publica_2024.ttl](rdf/instancias_salud_publica_2024.ttl) en el contexto predeterminado.

3. En **SPARQL**, ejecutar las [dos primeras consultas de 1C](#consultas-sparql). Con estos dos archivos se esperan **138.476 tripletas explícitas** y **8.109 recursos tipados** en siete clases.

4. Abrir el código de una consulta en las [tablas de 2A](#consultas-y-resultados-de-2a), copiarlo con sus prefijos y ejecutarlo en el mismo repositorio.

5. Exportar los resultados en CSV y compararlos con el archivo de la misma fila. Como comprobación rápida, C06 devuelve 12 meses y la suma de las atenciones es 2.592.

### Regenerar las muestras y las instancias RDF

Para repetir el procesamiento desde las fuentes oficiales se necesitan Python 3 con `pandas`, R con `rdflib` y los dos CSV originales. Si se parte de las [muestras publicadas](datos_muestreados/), se puede comenzar en el paso 4.

1. Colocar los dos CSV originales en la **raíz del repositorio**, conservando sus nombres. Estos archivos permanecen localmente y no deben añadirse al repositorio público sin verificar las condiciones de redistribución.

2. Desde la raíz, ejecutar la exploración y validación con los siguientes comandos.

   ```powershell
   python -m pip install pandas
   python scripts/eda_fuentes_salud_2024.py
   python scripts/validacion_cie_territorio_2024.py
   ```

3. Generar las muestras a partir de `resultados_validacion/cobertura_provincia_mes.csv`.

   ```powershell
   python scripts/muestreo_salud_2024.py
   ```

4. Abrir R en la raíz del proyecto. El script de transformación contiene una llamada a `setwd()` con una ruta local. Antes de ejecutar el script en otro equipo, comentar esa línea en la copia local o adaptarla a la raíz del proyecto.

   ```r
   install.packages("rdflib")  # Solo si no está instalado
   source("scripts/construccion_grafo_salud_2024.R", encoding = "UTF-8")
   ```

   El archivo generado se guarda en `resultados_1C/instancias_salud_publica_2024.ttl`. La copia versionada para la entrega se encuentra en `rdf/`.

5. Para comprobar la nueva generación, seguir los [pasos de GraphDB](#ejecutar-las-consultas-en-graphdb) en un repositorio vacío con el esquema y el Turtle recién generado.

Los tres scripts de Python localizan la raíz del proyecto con `CARPETA = Path(__file__).resolve().parent.parent`, ya que están en `scripts/`.

## Consideraciones y límites

- La integración se realiza a través de recursos compartidos, **no** mediante identificación de pacientes.
- Se conservaron los episodios con atributos idénticos, ya que la igualdad de columnas no prueba duplicación clínica.
- Los datos ausentes no se sustituyeron por información inventada. Tampoco se completaron códigos territoriales oficiales sin verificar sus equivalencias.
- El uso de una muestra con cuota mínima por provincia-mes permite cubrir todas las zonas y meses, pero **no reproduce directamente los volúmenes nacionales**.
- El grafo implementado en GraphDB es un prototipo académico para analizar registros sanitarios. Su alcance excluye la gestión operativa de los servicios de salud.

## Créditos y atribución

**Grupo 2 · Prácticas bimestrales 1 y 2**

- María Valentina Samaniego Vásquez
- María Esther Méndez Armijos
- Manuel Alberto Gómez Vásquez

**Asignatura** · Interoperabilidad y Explotación de Datos en Ecosistemas Heterogéneos.

Los conjuntos de datos proceden del **INEC** y del **MSP del Ecuador**. Los vocabularios empleados incluyen RDF/RDFS, XSD, Schema.org, Dublin Core, DCAT y SKOS. El repositorio reúne recursos técnicos y evidencias de una actividad académica.
