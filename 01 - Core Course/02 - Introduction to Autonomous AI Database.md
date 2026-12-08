# Introduction to Autonomous AI Database.

**Conceptos clave.**
`Autonomous AI Database`, `Converged database`, `OCI`, `Automatic indexing`, `SQL Quarantine`, `Real-time statistics`, `Automatic partitioning`, `Automatic materialized views`, `Exadata`, `Smart Scan`, `Autonomous AI Lakehouse`, `Autonomous Transaction Processing (ATP)`, `Autonomous JSON Database (AJD)`, `Apache Iceberg`, `Catalog`, `Serverless`, `Dedicated`.

> [!tip] Explicación inicial con IA.
> **Autonomous** significa que la base se administra sola, como un auto que se maneja solo. Las tareas que normalmente hace un DBA (crear índices, ajustar memoria, aplicar parches, respaldar, asegurar) las hace la propia base de forma automática. Oracle suele resumirlo en tres ideas: **self-driving** (se administra y ajusta sola), **self-securing** (se protege y se parchea sola) y **self-repairing** (se recupera de fallas sola).
> Este video explica **de dónde viene** (20+ años de automatizar poco a poco), **qué tipos hay** (según la carga de trabajo) y **dónde se despliega** (serverless o dedicated).

**Autonomous AI Database** revoluciona la gestión de datos: junta todas las tecnologías que Oracle construyó en más de 20 años en una sola **base de datos convergente** y automatiza la administración y la seguridad. Si además se usa **Oracle Cloud (OCI)**, Oracle también administra la infraestructura, así que las empresas se enfocan en desarrollar soluciones y en usar sus datos. El resultado es innovar más rápido, a menor costo y con la seguridad integrada.

## Evolución de la automatización.

Autonomous AI Database es el resultado de más de 20 años de evolución de Oracle:
- **9i.**
	- Administración automática de consultas y de transacciones.
- **10g.**
	- Gestión automática de memoria y espacio, y mejores estadísticas para monitorear el rendimiento, el uso de las aplicaciones y las sesiones.
- **11g.**
	- **Automated tuning**: herramientas para capturar y analizar la carga de trabajo, y **advisors** automáticos que recomiendan cómo mejorar el código y el rendimiento.
- **12c.**
	- Diseño para la nube: **container database** y **pluggable databases (PDBs)**, más clones refrescables automáticos (**automatic refreshable clones**).
- **18c.**
	- Formato **columnar**, administración del **flash cache** y carga de datos **in-memory** para acceso más rápido, reemplazando en parte estructuras pesadas como los índices.
- **19c.**
	- Automatización interna del SQL: **automatic indexing** (la base decide dónde hacen falta índices y los mantiene), **SQL Quarantine** y **real-time statistics**.
- **26ai.**
	- Suma la IA, **automatic partitioning**, **automatic materialized views** y gestión en tiempo real de los planes de ejecución; la base aprende y se ajusta sola.

Oracle también automatizó la **infraestructura** con **Exadata**, desde 2008: **Smart Scan**, escalamiento con **InfiniBand**, flash cache, **storage indexes**, offload de procesos (como data mining) al almacenamiento, soporte para JSON y XML, protección contra fallas, **in-memory columnar flash** y transferencia de bloques **Smart Fusion**. Junto con los servicios **Exadata Cloud**, forman la infraestructura sobre la que Autonomous AI Database corre en la nube prácticamente sin administración.

> [!tip] Explicación simple con IA.
> - **Cómo leer la evolución.** Cada versión automatizó algo que antes hacía un DBA a mano. Primero lo básico (memoria, espacio), luego recomendaciones (advisors), luego la nube (PDBs) y al final decisiones completas (crear índices, particionar). Autonomous es la suma de todo eso más IA.
> - **Ejemplo de automatic indexing.** Antes, un DBA revisaba qué consultas eran lentas y creaba un índice. Con 19c en adelante, la base detecta la consulta lenta, prueba un índice en invisible, mide si mejora y solo entonces lo activa.
> - **SQL Quarantine.** Si una consulta consume demasiados recursos (por ejemplo, un reporte mal escrito que tumba el servidor), la base la "pone en cuarentena" para que no vuelva a ejecutarse con ese plan.
> - **Por qué Exadata importa aquí.** Autonomous no es solo software: corre sobre hardware diseñado para Oracle, donde el almacenamiento filtra datos antes de mandarlos al servidor (**Smart Scan**). Es lo mismo que vimos como "Exadata offload" en AI Vector Search.

## Tipos según la carga de trabajo.

Autonomous AI Database se adapta a la carga de trabajo:
- **Autonomous AI Lakehouse.**
	- La siguiente generación del **Data Warehouse** de Oracle: junta todos los datos en una sola fuente con **Iceberg tables** y permite analítica e IA sobre los datos del negocio, combinándolos con **LLMs**.
- **Autonomous Transaction Processing (ATP).**
	- La base de datos Oracle tradicional, pero en formato autónomo y totalmente automatizada.
- **Autonomous JSON Database (AJD).**
	- El **document store** de Oracle; maneja documentos con NoSQL y permite buscarlos y administrarlos de forma eficiente.

### Autonomous AI Lakehouse.

Su objetivo es juntar todo lo del warehouse anterior en un diseño **Lakehouse**, sumarle IA y convertirlo en una sola fuente para analítica, reportes, revisión y monitoreo. Sus características:
- **Formato y ubicación irrelevantes.**
	- Soporta por completo **Apache Iceberg**, que usa **catalogs** para unir datos sin importar dónde estén, en la misma nube, en otra nube o en otras ubicaciones.
- **Open lake data accelerators.**
	- Combinan la optimización de consultas de la base con la gestión del warehouse sobre el data lake.
- **Rendimiento.**
	- **Parallel joins**, mejores funciones de agregación y **smart caching** de los datos que vienen de Iceberg, para evitar ir y venir entre ubicaciones.
- **Estadísticas automáticas.**
	- Recolecta la metadata necesaria para administrar el Lakehouse.

Beneficios:
- **Abierto a todas las tecnologías.**
	- Con Iceberg y sus catalogs, toda la funcionalidad del warehouse se aplica también a JSON (NoSQL), XML y otros datos.
- **Base para operaciones con IA.**
	- Permite crear aplicaciones interactivas donde se pide en lenguaje simple y se generan análisis y visualizaciones para analítica o cumplimiento, sin importar dónde estén los datos.

> [!tip] Explicación simple con IA.
> - **Data Warehouse contra Lakehouse.** Un **warehouse** es un almacén ordenado: los datos se limpian y se cargan en tablas antes de usarlos. Un **data lake** es un lago donde se tiran archivos de todo tipo (CSV, Parquet, JSON) tal cual, barato pero desordenado. El **Lakehouse** junta ambos: consultas con SQL de warehouse directo sobre los archivos del lago, sin tener que copiarlos.
> - **Apache Iceberg.** Es un **formato abierto de tablas** para archivos en un data lake (por ejemplo, en Object Storage o en S3). El **catalog** es el "índice" que dice qué archivos forman cada tabla y dónde están. Como es abierto, otras herramientas (Spark, Snowflake, Databricks) pueden leer las mismas tablas.
> - **Cuál elegir:**
> 	- **Lakehouse.** Reportes, BI, analítica sobre muchos datos (piensa en Power BI leyendo años de ventas).
> 	- **ATP.** Una aplicación transaccional: un ERP, un sistema de ventas, APEX.
> 	- **AJD.** Una app que solo guarda documentos JSON, por ejemplo una que antes usaba MongoDB.
> - **Dato del examen sobre AJD.** Es ATP con las mismas funciones a un **75% menos de precio**, pero con un **límite de 20 GB para datos que no son JSON**. Ver [[00 - Resume]].

## Opciones de despliegue.

Hay dos formas de desplegar Autonomous AI Database:
- **Serverless.**
	- Corre en **OCI**; se crea desde la consola de OCI, es totalmente elástica y pagas según creces. Oracle automatiza todo: infraestructura, base de datos, software, respaldos y muchas opciones de **high availability**.
- **Dedicated.**
	- Corre en tu propia nube privada dedicada u otra nube pública, con más personalización. Da mayor **aislamiento y control**: tú defines las políticas de aprovisionamiento, actualizaciones de software, disponibilidad, ubicación de los datos y su organización.

> [!tip] Conclusión resumen con IA.
> Para el examen:
> - **Qué es.** Una base convergente que se **administra, asegura y ajusta sola**, resultado de 20+ años de automatización (9i → 26ai) sobre infraestructura **Exadata**.
> - **Hitos por versión:**
> 	- **12c.** PDBs y nube.
> 	- **18c.** In-memory y columnar.
> 	- **19c.** Automatic indexing y SQL Quarantine.
> 	- **26ai.** IA, automatic partitioning y automatic materialized views.
> - **Tres tipos por carga:**
> 	- **Autonomous AI Lakehouse.** Analítica e IA; Apache Iceberg con catalogs.
> 	- **ATP.** Transacciones.
> 	- **AJD.** Documentos JSON.
> - **Despliegue.** **Serverless** en OCI (todo automatizado, elástico, pagas por uso) o **Dedicated** (más aislamiento y control de políticas).
>
> Analogía para el despliegue: **serverless** es rentar un departamento amueblado (no te preocupas de nada); **dedicated** es tener tu propia casa (tú decides cuándo remodelar, pero es tuya).
>
> Para verificar en la documentación de Oracle:
> - **Nombres de los servicios.** "Autonomous AI Lakehouse" parece ser el nuevo nombre de **Autonomous Data Warehouse (ADW)**.
> - **Opciones de Dedicated.** Qué incluye exactamente: **Exadata Cloud@Customer**, **Dedicated Exadata Infrastructure** en OCI, o la nube de otro proveedor (por ejemplo, Oracle Database@Azure).
