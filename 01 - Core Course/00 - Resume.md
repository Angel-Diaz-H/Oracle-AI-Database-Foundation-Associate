# 01 - Oracle AI Database 26ai.

Notas completas: [[01 - Oracle AI Database 26ai]]

**Conceptos clave.**
`Converged Database`, `Single engine`, `JSON data type`, `OSON`, `JSON Collection Tables`, `JSON Relational Duality Views`, `Property graph`, `Vertices`, `Edges`, `GRAPH_TABLE`, `MATCH`, `VECTOR data type`, `VECTOR_EMBEDDING`, `VECTOR_DISTANCE`, `FETCH APPROXIMATE`, `Vector index`, `HNSW`, `IVF`, `TARGET ACCURACY`.

> [!tip] Explicación inicial con IA.
> Toda la sección gira alrededor de una idea: **Oracle AI Database 26ai es un solo motor que maneja todos los tipos de datos con SQL**. Los videos muestran esa idea aplicada a tres tipos de datos: **JSON** (documentos), **Graphs** (relaciones) y **Vectors** (significado, para IA). Si entiendes qué problema resuelve cada uno y cómo se ve en SQL, tienes la sección.

## Base de datos convergente.

- **Problema.**
	- Los datos evolucionaron de tablas simples a muchos tipos especializados: documentos, espaciales, grafos, streaming, IoT, blockchain e IA. Tener una base distinta para cada uno complica todo.
- **Estrategia de Oracle.**
	- Un **single engine** donde distintos tipos de datos y cargas de trabajo (OLTP, analítica, IA) conviven y se acceden con SQL, incluso con preguntas en lenguaje natural.
- **No obliga a mover los datos.**
	- Se accede a datos distribuidos con **GoldenGate** (integrar y replicar), **Sharding** (repartir por geografía con un **global catalog**) o **PDBs remotas**.
- **Corre en cualquier lugar.**
	- On-premises (**Exadata** o hardware propio), nube privada, nube pública (**OCI**, **Azure**, **AWS**) o una mezcla.
- **Base relacional.**
	- Sigue siendo el centro por su consistencia: **constraints** y una **single source of truth**, más la optimización con indexes, paralelismo, materialized views y partitions.

## JSON.

- **Por qué lo usan los desarrolladores.**
	- No requiere diseñar un esquema antes, se mapea directo a los objetos de la app (sin **joins**) y funciona con REST y APIs NoSQL.
- **Problema de una base solo JSON (MongoDB).**
	- No tiene la consistencia ni la validación de una base relacional.
- **Tres formas de usar JSON en Oracle:**
	- **Columna `JSON` (hybrid table).**
		- Datos relacionales y JSON en la misma tabla.
	- **JSON Collection Table.**
		- Solo documentos y compatible con la **MongoDB API**.
	- **JSON Relational Duality View.**
		- Los mismos datos son **tablas y documentos JSON a la vez** (el "paradigm shift"); usa sintaxis tipo **GraphQL**, `@unnest` y `@insert @update @delete` para la seguridad.
- **OSON.**
	- Formato binario de Oracle para guardar JSON, optimizado para consultas.

## Graphs.

- **Para qué sirven.**
	- Encontrar **relaciones y caminos**: fraude bancario, redes de telecomunicaciones, recomendaciones.
- **Elementos.**
	- **Vertices** (puntos), **edges** (líneas, con o sin dirección) y **properties** en ambos.
- **Crear.**
	- `CREATE PROPERTY GRAPH` sobre tablas existentes; unas son **vertex tables** y otras **edge tables**.
- **Consultar.**
	- `SELECT … FROM GRAPH_TABLE(...)`:
		- `MATCH` define el patrón; `( )` son vertices y `-[ ]->` edges con dirección.
		- `IS` hace referencia a un label y `{1,3}` indica de 1 a 3 saltos (**hops**).
		- `WHERE` filtra, `ONE ROW PER STEP` da una fila por salto, `COLUMNS` define lo que se regresa y `VERTEX_ID` / `EDGE_ID` sirven para visualizar.
- **Algoritmos analíticos.**
	- Más de 60 algoritmos prebuilt, paralelos y en memoria (PageRank, Shortest Path, Louvain…).

## Vectors (AI Vector Search).

El flujo de la diapositiva final:
- **Generate.**
	- Un **embedding model** convierte texto, imágenes o video en un vector (números que representan el **significado**). Dentro de la base se carga un modelo **ONNX** con `DBMS_VECTOR.LOAD_ONNX_MODEL` y se usa `VECTOR_EMBEDDING()`; también se pueden generar fuera e importar.
- **Store.**
	- Columnas de tipo **VECTOR**, junto a los datos de negocio.
- **Search.**
	- `ORDER BY VECTOR_DISTANCE(...)` (métrica default **COSINE**; también EUCLIDEAN y DOT…) más `FETCH APPROXIMATE FIRST n ROWS ONLY`, combinado con un `WHERE` normal. Tipos de búsqueda: **similarity search**, **outlier search** y **RAG**.
- **Index.**
	- **Approximate vector indexes**: menos precisión a cambio de hasta **100x** más velocidad.
		- **INMEMORY NEIGHBOR GRAPH (HNSW).** Por capas y en memoria; el más rápido y preciso.
		- **NEIGHBOR PARTITIONS (IVF).** Clusters con K-means; escala sin límite.
		- **TARGET ACCURACY.** Se indica en porcentaje (recall); los índices se mantienen consistentes con el DML.
- **Escala.**
	- **RAC** (búsqueda en paralelo), **Exadata** (offload al almacenamiento), **partitioning** (un índice por partición) y **sharding** (índices locales por shard y soberanía de datos).

## Examen de la sección.

Resultado: **100**.

| # | Tema | Respuesta correcta | Trampa a evitar |
|---|---|---|---|
| 1 | Autonomous JSON Database (AJD) contra ATP | Mismas funciones que ATP a un **75% menos de precio** | AJD **sí** tiene límite: 20 GB de datos que no son JSON. La MongoDB API no es exclusiva de AJD. |
| 2 | "Puntos" y "líneas" de un Property Graph | **Vertices and Edges** | *Hops* son los saltos de una consulta; *labels* son etiquetas. |
| 3 | Generar embeddings dentro de la base | `DBMS_VECTOR.load_onnx_model` + `VECTOR_EMBEDDING()` | `VECTOR_DISTANCE` mide, `APPROXIMATE` acelera y el índice no genera vectores. |
| 4 | Formato binario de JSON en Oracle | **OSON** | **BSON** es el formato de MongoDB. |
| 5 | Para qué sirve `FETCH APPROXIMATE FIRST 10 ROWS ONLY` | Indica una búsqueda por similitud y regresa los top resultados ordenados por distancia | No es exacta al 100% ni cambia la métrica. |
| 6 | Qué organización elegir al crear un vector index | **INMEMORY NEIGHBOR GRAPH** si cabe en memoria; si no, **NEIGHBOR PARTITIONS** | Sin índice la búsqueda sí funciona (exacta). TARGET ACCURACY sí acepta porcentaje. |
| 7 | Algoritmos de grafos prebuilt en memoria | **Over 60** | No viene en los videos (Oracle hoy dice "más de 80"). |
| 8 | Cláusula de `GRAPH_TABLE` que define el patrón | **MATCH** | `VERTEX TABLES` es de `CREATE PROPERTY GRAPH`. |
| 9 | Valor central de la arquitectura convergente | Distintos tipos de datos y cargas juntos en **un solo motor basado en SQL** | No "fuerza" un modelo monolítico ni te hace elegir uno. |
| 10 | Mismos datos como filas y como JSON (paradigm shift) | **JSON/Relational Duality Views** | Las collection tables solo guardan documentos. |

> [!tip] Conclusión resumen con IA.
> Patrones que se repitieron en el examen y que seguramente vuelven en la certificación:
> - **Distractores con funciones reales en el lugar equivocado.** `VECTOR_DISTANCE` (mide) no genera vectores; `APPROXIMATE` (acelera) no es exacto; `VERTEX TABLES` (crear) no va en la consulta. Aprende **para qué sirve** cada palabra clave, no solo su nombre.
> - **Palabras absolutas = falsas.** Opciones con "always", "only", "forces", "requires" o "guarantees 100%" casi nunca son la respuesta en temas de la base convergente.
> - **Frases del curso casi textuales.** "Paradigm shift" lleva a Duality Views, "specify the pattern" a MATCH y "fits in memory" a Neighbor Graph.
> - **Preguntas fuera de los videos.** AJD contra ATP y el número de algoritmos no venían en estas lecciones; probablemente vienen de las secciones de Autonomous AI Database o de la documentación. Repásalas cuando llegues a la sección 02.
