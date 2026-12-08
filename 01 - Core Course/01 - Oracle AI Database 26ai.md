# Oracle AI Database 26ai Converged Value.

**Conceptos clave.**
`Converged Database`, `Oracle AI Database 26ai`, `Multi-cloud`, `On-premises`, `SQL`, `Constraints`, `Single source of truth`, `Raw format`, `Data Warehouse`, `Lakehouse`, `Graph`, `Streaming`, `IoT`, `Blockchain`, `Indexes`, `Materialized views`, `Partitions`.

> [!tip] Explicación inicial con IA.
> Una base de datos **convergente** es un solo motor que sabe manejar muchos tipos de datos (tablas, documentos, texto, datos espaciales, grafos, etc.) en lugar de tener una base de datos distinta para cada tipo. Piensa en una navaja suiza contra una caja llena de herramientas sueltas: con la navaja tu aplicación habla con un solo lugar y no tiene que sincronizar ni copiar datos entre varios sistemas. Esto importa porque cada base extra significa más integración, más copias de los mismos datos y más riesgo de que no coincidan.

La estrategia de Oracle es usar **Oracle AI Database 26ai** como un solo motor para todos los datos y cargas de trabajo de la empresa, y así simplificar el desarrollo de aplicaciones y el uso de los datos.

Lo importante de esta estrategia:
- **No obliga a mover todo a una sola base.**
	- Oracle AI Database 26ai funciona como motor, no como el único lugar donde deben vivir los datos.
- **Accede a datos distribuidos.**
	- Puede consultar datos en otras ubicaciones: **multi-cloud**, **on-premises** y otros tipos de bases como **MySQL** o **MongoDB**.

## Evolución de los datos.

Al principio todo era simple: los datos se guardaban en una **base de datos relacional** porque daba consistencia, permitía que muchos usuarios accedieran al mismo tiempo (**multi-access**) y manejaba las versiones de los datos por detrás. Se consultaba con **SQL**, que con el tiempo se volvió muy poderoso para dar a los datos la forma que necesita cada aplicación.

Después los datos se especializaron:
- **Nuevos tipos de datos.**
	- Imágenes, videos y documentos demasiado grandes para caber en una columna, además de **datos espaciales** y **texto**.
- **Analítica.**
	- **Data Warehouse.**
		- Lugar donde históricamente se juntaban los datos para análisis y reportes.
	- **Lakehouse.**
		- Evolución del warehouse: mantiene sus funciones y combina muchas otras tecnologías para generar vistas gráficas y hasta operaciones de IA.
	- **Graph y Streaming.**
		- Datos de grafos y datos en flujo continuo, muy usados hoy.

Las cargas de trabajo actuales más relevantes:
- **IA.**
	- Es la más importante hoy; necesita enormes cantidades de datos que deben alimentarse, organizarse y buscarse de forma muy eficiente.
- **Distribución geográfica de los datos.**
	- Se reparten por ubicación según necesidades de regulación o de rendimiento.
- **IoT.**
	- **Internet of Things**: manejo de objetos y sus movimientos a través de internet.
- **Blockchain.**
	- Usado sobre todo en finanzas por su seguridad y su control de propiedad muy detallado sobre los datos.

Cada una de estas cargas pide su propio tipo de almacenamiento, estructuras y lenguajes para acceder a los datos.

## Modelo relacional y SQL.

La base relacional se sigue usando por su consistencia y porque es **declarativa**: describes qué datos existen y cómo se ven, organizados en **tablas** de filas y columnas.

Sus características:
- **Constraints.**
	- Reglas que aseguran que cada fila sea única, para tener una **single source of truth**: un valor correcto y validado desde el cual se llega al resto de los datos relacionados.
- **Almacenamiento oculto.**
	- El usuario y SQL ven tablas, pero Oracle solo arma ese formato de tabla en memoria; en disco guarda los datos en **raw format** dentro de unidades de asignación para que la lectura y escritura (**I/O**) sea más rápida. Todo eso lo administra la base sin que el usuario lo note.

**SQL** permite cualquier operación sobre los datos, y su optimización ha avanzado en varios niveles:
- **Indexes.**
	- Mejoran la estructura de acceso a los datos.
- **Procesamiento en paralelo.**
	- Acceso a los datos usando varias instancias, servidores o sesiones a la vez.
- **Materialized views.**
	- Vistas que guardan datos ya combinados.
- **Partitions.**
	- Dividen grandes volúmenes de datos en partes.

> [!tip] Conclusión resumen con IA.
> La idea central para el examen: Oracle AI Database 26ai es una **base de datos convergente**, un solo motor que soporta muchos tipos de datos y cargas de trabajo (relacional, documentos, espacial, texto, grafos, analítica, IA) y que además puede acceder a datos que viven en otros lugares, sin obligarte a moverlos. La razón de esta estrategia es la historia que cuenta el video: los datos pasaron de tablas simples a muchos tipos especializados, y tener una base distinta para cada uno complica todo. Del modelo relacional recuerda tres cosas: **constraints** para una **single source of truth**, el almacenamiento físico oculto al usuario, y las técnicas de optimización (**indexes**, paralelismo, **materialized views** y **partitions**).

---

# Oracle's Converged AI Database Strategy.

Relacionado: [[#Oracle AI Database 26ai Converged Value.]]

**Conceptos clave.**
`Single engine`, `Natural language query`, `OLTP`, `Unstructured data`, `Vector`, `True Cache`, `GoldenGate`, `Lakehouse`, `Sharded database`, `Global catalog`, `Distributed architecture`, `NoSQL`, `Exadata`, `Private cloud`, `Public cloud`, `Multi-cloud`.

> [!tip] Explicación inicial con IA.
> Este video completa la idea del anterior: ya sabemos que hay muchos tipos de datos y cargas de trabajo; ahora se explica **cómo** Oracle los junta. La clave es separar dos cosas que suelen confundirse: **dónde viven los datos** y **por dónde se accede a ellos**. Oracle propone que el acceso pase por un solo motor, pero los datos pueden seguir en su lugar (otra base, otra nube, otro país). Es como un mesero que toma tu pedido y trae platos de varias cocinas: tú solo hablas con él.

La estrategia de Oracle es que las aplicaciones accedan a todos sus tipos de datos a través de un solo motor, **Oracle AI Database 26ai**, sin importar dónde estén guardados esos datos. Juntarlo todo en una sola base simplifica mucho la administración, pero no es obligatorio: muchas empresas ya tienen estructuras existentes y no quieren moverlas, por ejemplo por temas de seguridad o de propiedad de los datos.

## Un solo motor para todo.

El motor maneja automáticamente el **SQL** y Oracle ofrece módulos y agentes, sobre todo para IA, que generan el código por ti a partir de una pregunta simple:
- **Pregunta en lenguaje natural.**
	- El usuario escribe una pregunta normal.
- **División interna.**
	- Por detrás, la pregunta se convierte en **SQL**, **JSON** o el formato que haga falta.
- **Respuesta combinada.**
	- Se extraen los distintos tipos de datos necesarios, se combinan y se regresa una sola respuesta al usuario.

Así se elimina la necesidad de tener varias bases de datos y se reduce la complejidad. El motor es compatible con cualquier estructura:
- **Workloads.**
	- **OLTP**, IA, gráficos y análisis.
- **Tipos de datos.**
	- Relacionales, multimedia, espaciales, documentos, etc.
- **Capacidades del motor.**
	- Seguridad, **disaster recovery**, **high availability**, escalamiento, paralelismo, transacciones y consistencia de datos.

Beneficios de tenerlo todo en un ambiente simplificado:
- **Desarrollo más simple.**
	- Escribir código de aplicaciones es más fácil, incluso para apps en celulares y otros dispositivos portátiles.
- **Administración centralizada.**
	- Seguridad, **patching** y la evolución futura de los datos y su estructura se manejan desde la misma base.
- **Búsqueda simultánea.**
	- Se puede buscar al mismo tiempo en datos relacionales, **unstructured**, **graph** y **vector**, estén en una sola base o en varias fuentes.
- **Menos carga de cumplimiento.**
	- Según el video, reduce alrededor de un 75% del trabajo regulatorio relacionado con el patching y la seguridad.
- **Acceso más rápido.**
	- La función **True Cache** acelera el acceso a datos estructurados, de grafos y documentos **JSON**.

## Datos distribuidos.

Los datos no tienen que estar en una sola fuente; Oracle soporta por completo la **distributed architecture**:
- **GoldenGate.**
	- Toma datos de distintas bases (Oracle u otras) y los junta en un **Lakehouse** para análisis, o los replica para **high availability**.
- **Sharded database.**
	- Si los datos están en bases Oracle, se pueden repartir en **shards** con un **global catalog** para cumplir requisitos de distribución geográfica.

Con esta gestión descentralizada ya no hace falta juntar todo para tener simplicidad: los datos se usan donde están, en **private cloud**, **public cloud** o **multi-cloud**, incluyendo big data, documentos en **NoSQL**, datos en **streaming** e **IoT**.

## Dónde se ejecuta.

Oracle AI Database 26ai no solo corre en Oracle Cloud, corre en cualquier lugar:
- **On-premises.**
	- En **Oracle Exadata** (sistema de ingeniería de Oracle) o en hardware propio del cliente.
- **Private cloud.**
	- Instalada en la nube privada que construya el cliente.
- **Public cloud.**
	- **OCI**, **Azure**, **AWS** u otras.
- **Combinación.**
	- Cualquier mezcla de las anteriores.

> [!tip] Conclusión resumen con IA.
> Para el examen recuerda la frase central: **un solo motor para acceder a todos los datos, sin obligarte a moverlos**. Consolidar en una sola base es la opción más simple, pero Oracle también ofrece caminos para datos que se quedan donde están: **GoldenGate** (integrar y replicar entre bases, incluso de otros fabricantes) y **Sharding** (repartir datos de bases Oracle por geografía con un **global catalog**). Además, la base corre en todos lados: on-premises con **Exadata**, nube privada, nube pública (OCI, Azure, AWS) o una mezcla.
>
> Para verificar en la documentación de Oracle: la función que convierte lenguaje natural a SQL probablemente es **Select AI**, pero el video no la nombra. **True Cache** es un caché en memoria que se coloca delante de la base principal para quitarle carga de lectura. El dato del 75% sonó poco claro en la transcripción, así que no lo tomes como cifra exacta sin confirmarlo.

---

# Using JSON in the Oracle AI Database 26ai.

Relacionado: [[#Oracle's Converged AI Database Strategy.]]

**Conceptos clave.**
`JSON`, `Schema-flexible`, `Impedance mismatch`, `REST`, `NoSQL API`, `CRUD`, `MongoDB API`, `JSON data type`, `Hybrid tables`, `OSON`, `JSON Collection Tables`, `ANSI SQL`, `JSON Relational Duality Views`, `GraphQL`, `@unnest`, `@insert`, `@update`, `@delete`.

> [!tip] Explicación inicial con IA.
> **JSON** es una forma de escribir datos como texto con pares `"clave": valor`, que puede tener objetos y listas dentro de otros. A los desarrolladores les gusta porque se parece mucho a los objetos que ya usan en su código: guardas el objeto tal cual, sin pensar en tablas. El problema es que las bases puramente documentales no dan las garantías de una base relacional (validación, consistencia, análisis con SQL). Este video explica cómo Oracle junta las dos cosas en tres niveles: una **columna JSON** dentro de una tabla normal, una **tabla de colección** que solo guarda documentos, y las **duality views**, donde los mismos datos son tablas y documentos a la vez.

## Qué es JSON.

**JSON** guarda los datos en un formato plano, pero con valores anidados, sin necesidad de diseñar estructuras complejas. Ejemplo de la diapositiva:

```json
{
  "movie_id" : 1652,
  "title"    : "Iron Man 2",
  "date"     : "2010-05-07",
  "cast"     : [ "Robert Downey Jr.", "Larry Ellison", ... ]
}
```

Por qué lo prefieren los desarrolladores:
- **Schema-flexible and easy.**
	- No hay que diseñar un esquema antes (**no upfront schema design**): guardas los datos como la aplicación los quiere usar.
	- Lo leen fácil las personas y también las computadoras, lo que ayuda incluso en ambientes de IA.
- **Less impedance mismatch.**
	- Se mapea directo a los objetos de la aplicación (por ejemplo, una clase `Movie` con `movie_id`, `title`, `date` y `cast`).
	- Soporta estructuras anidadas y se lee o escribe sin hacer **joins**.
- **Easy data access.**
	- Compatible con **REST** para enviar datos por la red y con **NoSQL (document store) API**.
	- Operaciones **CRUD** (crear, leer, actualizar, borrar) sencillas; el código es más rápido de escribir y más fácil de leer.

La diapositiva compara buscar un cliente con una API de documentos contra hacerlo con un SQL armado como texto:

```js
c = customers.find({lastName: Smith});
// versus
stmt = "SELECT id, data FROM customers WHERE data.lastName = 'Smith'";
rs = execute(stmt);
```

El problema de usar solo una base JSON, como **MongoDB**, es que no tiene la validación y consistencia de una base relacional. Por eso Oracle ha trabajado durante varias versiones para integrar JSON dentro de la base: según el audio, empezó en la versión **12c** (la diapositiva marca el **JSON Data Type** desde **21c**), luego se volvió compatible con MongoDB y hoy los mismos datos se pueden acceder con **SQL**, con JSON y con las **MongoDB APIs**.

## SQL Meets JSON.

Al combinar SQL y JSON se obtiene la flexibilidad de JSON para escribir aplicaciones, y SQL aporta consistencia, validaciones y análisis. Hay dos formas básicas:
- **JSON data type (hybrid tables).**
	- Una tabla relacional normal con una columna de tipo `JSON`; los datos relacionales y JSON quedan lado a lado en sus formatos nativos (**hybrid tables**).
	- El JSON se guarda en **OSON**, el formato binario de Oracle optimizado para consultas.
- **JSON Collection Tables.**
	- Una tabla que solo guarda documentos JSON; se crea, consulta y actualiza con **SQL DDL** normal.
	- Es una colección compatible con **MongoDB**: las aplicaciones escritas con la MongoDB API funcionan sobre ella, aunque por dentro los datos sigan en **OSON**.
	- Se puede usar **ANSI SQL** estándar sobre ella para consultas y análisis.

```sql
-- Hybrid table
CREATE TABLE movies (
  id    number PRIMARY KEY,
  title varchar2(50),
  year  number,
  data  JSON
);

-- Collection table
CREATE JSON COLLECTION TABLE movies;
```

La diapositiva **Oracle AI Database 26ai: The Leading Database for JSON** muestra muchas otras funciones, entre ellas: **JSON Type Domains**, **AI Vector Support in JSON Type**, **$sql Command**, **JSON Schema Validation and Describe**, **Support for MongoDB's Aggregation Pipeline**, índices en la MongoDB API (**singleton**, **array**, **TTL**, **search**), **JSON in Property Graphs**, **JSON Search Index Sync Auto**, **Fast Refreshable JSON Materialized Views**, **Multivalue Any-Type Index**, **JSON External Tables** y **Improved Exadata Smart Scans**.

## JSON Relational Duality Views.

Las **duality views** son el siguiente paso, un cambio de paradigma: no solo ponen JSON al lado de los datos relacionales, sino que permiten acceder a **los mismos datos** con SQL o como documentos JSON al mismo tiempo. Cualquier cambio se maneja de forma consistente y se refleja automáticamente en todas las consultas.

Cómo funcionan:
- **Almacenamiento.**
	- Por dentro los datos se guardan en **tablas** y se administran con todo lo que ofrece SQL y la base relacional.
	- Cuando una aplicación pide un documento, el JSON se arma en memoria y se le entrega; si hace falta, los mismos datos también se pueden ver como un **graph**.
- **Uso.**
	- Se crean tan fácil como una tabla o una vista.
	- Se consultan y actualizan con la **document API**, con la **MongoDB API** (totalmente compatible) o con **SQL**.

Así se cumple la idea del video anterior: un solo motor donde los datos relacionales, documentos y grafos conviven.

### Ejemplo: agenda de asistentes a una conferencia.

La vista se define con una sintaxis parecida a **GraphQL** y refleja la forma del JSON que se quiere obtener. Se indican las tablas que contienen los datos del documento: **ATTENDEE**, **ATTENDEE_SESSION**, **SESSION** y **SPEAKER**.

```sql
CREATE JSON DUALITY VIEW attendeeSchedule
AS attendee
{
  _id      : aid
  name     : name
  company  : company
  schedule : attendee_sessions @delete @insert @update
  [ {
      session @unnest
      {
        code    : sid
        session : sname
        time    : time
        room    : room
        speaker @unnest
        {
          speaker : sname
        }
      }
  } ]
}
```

Al consultar la agenda de Jill, la aplicación recibe un documento listo para usar:

```json
{
  "_id"     : "3245",
  "name"    : "Jill",
  "company" : "ACME Inc",
  "schedule": [
    { "code": "DB12", "session": "SQL", "time": "14:00", "room": "A102", "speaker": "Adam" },
    ...
  ]
}
```

Además de dar los datos en la forma exacta que la aplicación necesita, la vista **aplica seguridad**:
- **@delete @insert @update.**
	- Según el video, permiten que los asistentes se agreguen, se quiten o actualicen su información.
- **Datos de sesión y speaker.**
	- No se pueden modificar desde esta vista; un asistente no puede cambiar el salón ni el speaker asignado a una sesión.

La base sigue aplicando estas reglas por detrás, y como los datos siguen en tablas, se pueden usar con SQL para cualquier análisis.

> [!tip] Conclusión resumen con IA.
> Para el examen, ubica las tres formas de usar JSON en Oracle y cuándo conviene cada una:
> - **Columna `JSON` (hybrid table).** Tabla normal con una columna de documentos.
> - **JSON Collection Table.** Solo documentos, compatible con MongoDB.
> - **JSON Relational Duality View.** Datos guardados en tablas normalizadas que se exponen como documentos JSON; puedes leer y escribir por cualquiera de los dos lados y todo queda consistente.
>
> En los tres casos el JSON se guarda en binario **OSON**. En el ejemplo, `@unnest` sube los campos de un objeto anidado al nivel del objeto padre (por eso `speaker` aparece junto a `room` y no dentro de otro objeto), y `@insert`, `@update` y `@delete` indican qué partes del documento se pueden modificar; lo que no las tiene queda de solo lectura.
>
> Para verificar en la documentación de Oracle: el audio dice que JSON llegó en **12c** y la diapositiva dice **JSON Data Type since 21c**. Probablemente ambas cosas son ciertas: en 12c se podía guardar JSON como texto y validarlo, y el tipo de dato nativo `JSON` llegó en 21c. Las duality views aparecieron en la versión 23ai. También confirma el ejemplo de seguridad: en el código, `@delete @insert @update` está sobre `attendee_sessions`, así que lo más probable es que permita a Jill agregar o quitar sesiones de su agenda, más que editar sus propios datos personales.

---

# Graphs in Oracle AI Database 26ai.

Relacionado: [[#Oracle AI Database 26ai Converged Value.]]

**Conceptos clave.**
`Graph`, `Property graph`, `Vertices`, `Edges`, `Directed edge`, `Undirected edge`, `Properties`, `GRAPH_TABLE`, `MATCH`, `WHERE`, `COLUMNS`, `IS`, `Multi-hop query`, `ONE ROW PER STEP`, `VERTEX_ID`, `EDGE_ID`.

> [!tip] Explicación inicial con IA.
> Piensa en un mapa del metro: las **estaciones** son puntos y las **vías** son las conexiones entre ellos. Un **graph** guarda los datos así, como puntos y conexiones. En SQL normal preguntas *"¿qué datos tiene esta fila?"*; con un grafo preguntas *"¿cómo se conecta esto con aquello y por qué camino?"*.
> - **El problema que resuelve.** Con tablas, cada salto entre registros es un **JOIN** más. Si no sabes cuántos saltos hay (1, 2, 3…), tendrías que escribir una consulta para cada caso. El grafo te deja decir "de 1 a 3 saltos" en una sola línea.
> - **Lo importante.** En Oracle el grafo **no es otra base de datos**: se define encima de tus tablas normales y se consulta con una sintaxis parecida a SQL.

El video da una visión general de cómo funcionan los grafos en Oracle AI Database 26ai, sin cubrir todas sus funciones: cómo crear un **property graph** para consultar, analizar y visualizar mejor los datos, y en qué casos se usa.

## Para qué sirven.

Un grafo sirve para mostrar **relaciones** entre datos: se definen conexiones y luego se mapea cómo se relacionan. Ejemplos del video:
- **Red de telecomunicaciones.**
	- Ver cómo el sistema de comunicación conecta a todas las personas de distintas zonas.
- **Transacciones bancarias.**
	- Mapear la relación entre cuentas y transferencias para detectar patrones, por ejemplo **fraude** o clientes con más transacciones a quienes ofrecer beneficios.

> [!tip] Más casos de uso con IA.
> - **Fraude en círculo.** El dinero sale de A, pasa por B y C y regresa a A para "lavarse". En una tabla no se nota; en un grafo se ve como un ciclo.
> - **Recomendaciones.** "Clientes que compraron lo mismo que tú también compraron…": cliente → producto → otro cliente → otro producto.
> - **Redes sociales.** "Amigos de tus amigos" o "¿a cuántas personas de distancia estás de alguien?".
> - **Cadena de suministro.** Si un proveedor falla, ¿qué productos y clientes se ven afectados en cadena?
> - **Sistemas de TI.** Qué aplicaciones dependen de qué servidor o base de datos, para saber qué se cae si uno falla.
> - **Organigramas.** Quién le reporta a quién, en varios niveles hacia arriba o hacia abajo.

## Qué es un graph.

Un **graph** es un modelo para representar relaciones entre puntos de datos. Tiene tres elementos:
- **Vertices.**
	- Los puntos que definimos para ver sus conexiones y relaciones.
- **Edges.**
	- Los caminos que conectan los puntos; pueden tener dirección (**directed**) o no tenerla (**undirected**).
- **Properties.**
	- Tanto vertices como edges pueden tener sus propias propiedades para describir mejor la relación.

> [!tip] Explicación simple con IA.
> Con el ejemplo del banco:
> - **Vertex = una cuenta bancaria.** Sus properties serían el número de cuenta, el titular o el saldo.
> - **Edge = una transferencia.** Sus properties serían el monto y la fecha.
> - **Dirección = de quién a quién.** La transferencia de B a C es `B → C`; no es lo mismo que de C a B. Un edge sin dirección sería algo como "A y B son amigos", que vale para los dos lados.
>
> Traducido a tablas: una tabla `BANK_ACCOUNTS`, donde cada fila es un vertex, y una tabla `BANK_TRANSFERS`, donde cada fila es un edge con columnas de cuenta origen y cuenta destino. El grafo solo le dice a Oracle cómo interpretar esas tablas.

## Crear el property graph.

Se crea un **property graph** con un nombre (en el ejemplo, `bank_graph`) y se definen:
- **Vertex tables.**
	- Las tablas que se usan como vertices.
- **Edge tables.**
	- Las tablas que se usan como edges, junto con las referencias que indican cómo cada edge conecta a los vertices.

> [!tip] Ejemplo con IA.
> Un ejemplo de cómo se vería; es ilustrativo, así que verifica la sintaxis exacta en la documentación de Oracle (**SQL Property Graphs**):
> ```sql
> CREATE PROPERTY GRAPH bank_graph
>   VERTEX TABLES (
>     bank_accounts KEY (id)
>       PROPERTIES (id, name, balance)
>   )
>   EDGE TABLES (
>     bank_transfers KEY (txn_id)
>       SOURCE KEY (src_acct_id) REFERENCES bank_accounts (id)
>       DESTINATION KEY (dst_acct_id) REFERENCES bank_accounts (id)
>       PROPERTIES (amount, txn_date)
>   );
> ```
> - **SOURCE / DESTINATION.** Son las "referencias" de las que habla el video: le dicen a Oracle qué columna es el origen y cuál el destino de cada transferencia. De ahí sale la dirección de la flecha.
> - **No se copian datos.** El grafo es como una vista: si insertas una transferencia nueva en la tabla, el grafo ya la "ve".

## Consultar el graph.

Después de crearlo, se consulta con un `SELECT` y el resultado se pasa a herramientas que dibujan el grafo. El código de grafos en Oracle está diseñado para parecerse a **SQL**, para que analistas y desarrolladores con experiencia lo entiendan fácil. Según el video, también hay una versión open source para la visualización.

Ejemplo de la diapositiva: descubrir **movimientos indirectos de dinero** desde la cuenta **B** hasta la cuenta **E**, con un máximo de tres saltos.

```sql
SELECT *
FROM GRAPH_TABLE (
  bank_graph
  MATCH (v1)-[is BANK_TRANSFERS]->{1,3} (v2)
    WHERE v1.id = 'B'
    AND   v2.id = 'E'
    ONE ROW PER STEP (s, e, d)
  COLUMNS (
    vertex_id(s) as s_id,
    vertex_id(d) as d_id,
    edge_id(e)   as e_id
  )
);
```

Partes de la consulta:
- **GRAPH_TABLE.**
	- Ejecuta una consulta de patrón (**graph pattern query**) sobre un property graph.
- **MATCH.**
	- Define el patrón que se busca.
	- **`( )` vertices.**
		- Una variable entre paréntesis, como `v1`, permite usar sus propiedades en el resto de la consulta sin redefinirlo.
	- **`-[ ]->` edge con dirección.**
		- `-[ ]-` se usa para edges sin dirección. Aquí no se pone variable en el edge porque es una consulta de varios saltos (**multi-hop**); con un solo salto sí se podría.
	- **`IS`.**
		- Hace referencia a una etiqueta (**label**), en este caso `BANK_TRANSFERS`.
	- **`{1,3}`.**
		- Número de saltos a recorrer: de uno a tres, inclusive.
- **WHERE.**
	- Filtra condiciones; las propiedades se referencian con **dot notation** (`v1.id`).
- **ONE ROW PER STEP.**
	- Regresa una fila por cada salto del camino encontrado, lo que permite visualizar consultas multi-hop.
- **COLUMNS.**
	- Indica qué propiedades del grafo se pasan al `SELECT` externo.
- **VERTEX_ID y EDGE_ID.**
	- Funciones que identifican cada vertex y edge del resultado para mostrarlo en cualquier herramienta de visualización compatible.

> [!tip] Explicación simple con IA.
> **La consulta en español:** *"En el grafo `bank_graph`, busca caminos que salgan de la cuenta B y lleguen a la cuenta E siguiendo transferencias en su dirección, de 1 a 3 saltos. Por cada salto del camino, dame una fila con el origen (`s`), la transferencia (`e`) y el destino (`d`)."*
>
> **Resolviéndolo con el diagrama de la diapositiva.** Siguiendo las flechas:
> - B → H, pero H no tiene flechas de salida: camino muerto.
> - B → Z: camino muerto.
> - B → C → D → E: **llega en 3 saltos**. Es el camino que encuentra la consulta.
>
> Con `ONE ROW PER STEP`, el resultado tendría una fila por salto:
>
> | Paso | s_id (origen) | e_id (transferencia) | d_id (destino) |
> |---|---|---|---|
> | 1 | B | B→C | C |
> | 2 | C | C→D | D |
> | 3 | D | D→E | E |
>
> Una herramienta de visualización toma esas filas y dibuja el camino resaltado.
>
> - **Por qué importa.** Puede que B nunca le haya transferido directo a E, pero el dinero sí le llegó pasando por C y D. Eso es justo lo que se busca en fraude o lavado de dinero.
> - **"Hubs" o "hops".** En el audio se dice *hubs*, pero se refiere a **hops** (saltos), como dice la diapositiva. El audio también menciona saltos hacia F y H; siguiendo las flechas del diagrama, el único camino válido de B a E es B → C → D → E.
> - **Sin grafo.** Tendrías que escribir tres consultas, una con 1 JOIN, otra con 2 y otra con 3 sobre la tabla de transferencias, y unirlas con `UNION`. `{1,3}` hace todo eso en una línea.

> [!tip] Conclusión resumen con IA.
> Para el examen:
> - **Vocabulario.** Un **graph** tiene **vertices** (puntos), **edges** (conexiones, con o sin dirección) y **properties** en ambos.
> - **Cómo se crea.** Con `CREATE PROPERTY GRAPH` sobre tablas existentes: unas tablas son vertices y otras edges, con referencias de origen y destino.
> - **Cómo se consulta.** Con `SELECT … FROM GRAPH_TABLE(...)`, usando `MATCH` para el patrón, `WHERE` para filtrar, `COLUMNS` para lo que se regresa, `{n,m}` para el número de saltos, `ONE ROW PER STEP` para una fila por salto y `VERTEX_ID` / `EDGE_ID` para visualizar.
> - **Casos típicos.** Fraude bancario, redes de telecomunicaciones, recomendaciones y redes sociales.
>
> Para verificar en la documentación de Oracle: esta sintaxis sigue el estándar **SQL/PGQ** (parte de SQL:2023), que Oracle soporta desde la versión 23ai. El video menciona "algoritmos analíticos" (como PageRank o shortest path) pero no los explica; suelen estar en **Oracle Graph Server / PGX**, que es aparte de las consultas SQL. Tampoco queda claro qué versión open source menciona el audio; podría ser **PGQL** o la herramienta **Graph Visualization**.

---

# Vectors in the Oracle AI Database 26ai.

**Conceptos clave.**
`Vector`, `AI Vector Search`, `VECTOR data type`, `Vector embedding`, `Semantic search`, `Structured data`, `Unstructured data`, `LLM`, `Similarity search`, `Outlier search`, `RAG`, `Vector distance`, `VECTOR_DISTANCE`, `Cosine`, `Euclidean`, `Dot product`, `Proximity search`.

> [!tip] Explicación inicial con IA.
> Un **vector** es una lista de números que representa el **significado** de algo: un texto, una imagen, un video. Imagina un mapa donde cada idea tiene coordenadas. "Perro" y "cachorro" quedan muy cerca, "gato" un poco más lejos y "factura" muy lejos.
> - **Quién genera los números.** Un **embedding model** (un modelo de IA) lee el texto o la imagen y devuelve el vector. Ese vector es el **vector embedding**.
> - **Tamaño.** En el ejemplo del mapa hay 2 números (x, y), pero los embeddings reales tienen cientos o miles de números (dimensiones). La idea es la misma: cosas parecidas, vectores cercanos.
> - **Por qué importa.** Una búsqueda normal (`LIKE '%lenta%'`) solo encuentra palabras exactas. Una búsqueda por vectores encuentra cosas que **significan** lo mismo aunque usen otras palabras ("la laptop va muy lenta" ≈ "el equipo tarda mucho en responder").

El video presenta **AI Vector Search**, una de las nuevas funciones de Oracle AI Database 26ai: qué es un vector, cómo se guarda con el tipo de dato **VECTOR** junto a los datos de negocio y cómo se generan y usan los **vector embeddings** para hacer búsquedas por similitud.

## Qué es un vector.

Un **vector** es un conjunto de números y es una parte fundamental de las aplicaciones de IA que buscan similitudes. Funciona como los vectores matemáticos que ya conocemos, por ejemplo uno geográfico con latitud y longitud, o uno en una gráfica que indica distancia y dirección entre dos puntos. Los vectores de IA hacen lo mismo: traducen los datos a números que representan su **significado**.

Con ellos se pueden describir documentos, imágenes y videos:
- **Documentos.**
	- El vector guarda el significado del documento.
- **Imágenes.**
	- Describir la foto no basta. Con dos fotos del mismo perro, una triste y otra feliz, importa también el contenido semántico (**semantic content**).

Oracle AI Database 26ai tiene funciones integradas para **generar** vectores y **usarlos** en búsquedas por similitud. Los guarda de forma nativa al lado de los datos de negocio, para apoyar pronósticos y otras operaciones.

Ejemplos del video:
- **Reporte de incidente.**
	- Un reporte de soporte de una laptop con producto, severidad, síntomas, estatus y sistema operativo se representa como vector. Así se buscan incidentes similares y se acota el resultado con condiciones, por ejemplo un producto o un síntoma específico.
- **Fotografía.**
	- En lugar de describirla por sus pixeles y colores, se describe por su significado: un abeto Douglas, un puente al fondo, un río bajo el puente, un excursionista y el sendero. Otras fotos con vectores parecidos muestran escenas o actividades parecidas.

> [!tip] Explicación simple con IA.
> - **Lo valioso es "al lado de los datos de negocio".** Puedes mezclar en una sola consulta SQL la búsqueda por significado con filtros normales, por ejemplo *"incidentes parecidos a este, pero solo de laptops modelo X con Windows"*. Sin esto, tendrías una base de vectores aparte y otra base relacional, y juntar ambas te tocaría en el código.
> - **Ejemplo ilustrativo** (la sintaxis probablemente se ve en la parte 2; verifícala en la documentación de Oracle):
>
> ```sql
> SELECT incident_id, summary
> FROM   incidents
> WHERE  product = 'Laptop X'
> ORDER  BY VECTOR_DISTANCE(embedding, :mi_incidente, COSINE)
> FETCH  FIRST 5 ROWS ONLY;
> ```
>
> En español: *"de los incidentes de la Laptop X, ordénalos del más parecido al menos parecido a mi incidente y dame los 5 primeros"*.

## AI Vector Search.

**AI Vector Search** entiende la **semántica** de un elemento, no solo cómo está escrito: no traduce palabra por palabra, sino que entiende qué se describe en todo el texto, imagen, video o dato de negocio. Combina la búsqueda en datos **estructurados** (los que viven en tablas y esquemas) con datos **no estructurados**, y se apoya en **large language models** (**LLM**) para que las aplicaciones interactúen con los usuarios en lenguaje natural.

Tipos de búsqueda que soporta:
- **Similarity search.**
	- Encuentra datos muy parecidos entre sí.
- **Outlier search.**
	- Encuentra elementos fuera de lo normal, que no están cerca de ninguna tendencia o grupo (**cluster**) de puntos.
- **RAG (Retrieval Augmented Generation).**
	- Combina un LLM con los datos de negocio para que las respuestas de las aplicaciones sean más realistas e interactivas.

> [!tip] Casos de uso con IA.
> - **Similarity search.** "Productos parecidos a este", "currículums parecidos a esta vacante", "tickets de soporte ya resueltos parecidos a este nuevo".
> - **Outlier search.** Una transacción que no se parece a las compras normales de un cliente (posible fraude), o la lectura de un sensor que se sale del patrón (posible falla).
> - **RAG.** Un chatbot que responde con los manuales de tu empresa. Funciona en tres pasos:
> 	1. Convierte la pregunta en vector.
> 	2. Busca los fragmentos de documentos más parecidos.
> 	3. Se los da al LLM junto con la pregunta para que responda con **tus** datos y no invente.

## Vector distance.

La **vector distance** es un valor calculado que indica qué tan cerca están dos vectores. Oracle tiene la función **VECTOR_DISTANCE**, que recibe dos vectores y la métrica con la que se calcula la distancia:
- **Cosine.**
	- Es la métrica por defecto.
- **Euclidean.**
	- Otra de las opciones.
- **Dot product.**
	- Otra de las opciones; hay más, para elegir la que mejor represente el conjunto de datos.

Con las distancias calculadas se hace una **proximity search** para encontrar los vectores más cercanos. En el ejemplo de la diapositiva **Vector Similarity Search**, los incidentes de laptops lentas quedan juntos (**similar**) y el de un monitor que parpadea queda lejos (**not as similar**). Los puntos cercanos son problemas parecidos; los lejanos tienen más desviación respecto a los demás.

> [!tip] Explicación simple con IA.
> Con dos vectores sencillos, `A = [1, 1]` y `B = [2, 2]`:
> - **Euclidean.** Es la distancia en línea recta, como medir con regla; aquí da ≈ 1.41, porque B está "más lejos" del origen.
> - **Cosine.** Mide si apuntan en la **misma dirección**, sin importar el largo; aquí la distancia es 0, porque apuntan exactamente igual. Por eso es buena para texto: un párrafo corto y uno largo sobre el mismo tema "apuntan" igual.
> - **Dot product.** Combina dirección y tamaño; se usa mucho cuando el modelo de embeddings lo recomienda.
>
> **Regla práctica:** usa la métrica que recomiende el modelo de embeddings con el que generaste los vectores. Si no sabes, **cosine** es la más común para texto, y por eso es la default.

> [!tip] Conclusión resumen con IA.
> Para el examen:
> - **Vector.** Lista de números que representa el **significado** de un dato.
> - **Embedding.** El vector que genera un **embedding model** a partir de texto, imágenes o video.
> - **Dónde se guarda.** En Oracle AI Database 26ai, en columnas de tipo **VECTOR**, junto a los datos de negocio.
> - **Para qué se usa.** **AI Vector Search** permite **similarity search**, **outlier search** y **RAG**.
> - **Cómo se mide.** La cercanía se calcula con `VECTOR_DISTANCE`, con métricas como **COSINE** (default), **EUCLIDEAN** y **DOT**: entre más cerca, más parecidos.
>
> Para verificar en la documentación de Oracle: el nombre exacto de cada métrica en SQL (por ejemplo `DOT` o `EUCLIDEAN_SQUARED`) y si hay otras como `MANHATTAN`, `HAMMING` o `JACCARD`.
