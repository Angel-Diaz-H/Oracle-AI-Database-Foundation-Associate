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
`Vector`, `AI Vector Search`, `VECTOR data type`, `Vector embedding`, `VECTOR_EMBEDDING`, `ONNX`, `DBMS_VECTOR.LOAD_ONNX_MODEL`, `Semantic search`, `Structured data`, `Unstructured data`, `LLM`, `Similarity search`, `Outlier search`, `RAG`, `Vector distance`, `VECTOR_DISTANCE`, `Cosine`, `Euclidean`, `Dot product`, `Proximity search`, `FETCH APPROXIMATE`, `Vector index`, `Neighbor Partition Vector Index`, `IVF`, `K-means`, `Centroid`, `Neighbor Graph Vector Index`, `HNSW`, `TARGET ACCURACY`, `Recall`, `Transactional consistency`, `DML`, `RAC`, `Exadata offload`, `Partitioning`, `Sharding`, `Sharding catalog`, `Data sovereignty`, `Remote PDB`.

> [!tip] Explicación inicial con IA.
> Un **vector** es una lista de números que representa el **significado** de algo: un texto, una imagen, un video. Imagina un mapa donde cada idea tiene coordenadas. "Perro" y "cachorro" quedan muy cerca, "gato" un poco más lejos y "factura" muy lejos.
> - **Quién genera los números.** Un **embedding model** (un modelo de IA) lee el texto o la imagen y devuelve el vector. Ese vector es el **vector embedding**.
> - **Tamaño.** En el ejemplo del mapa hay 2 números (x, y), pero los embeddings reales tienen cientos o miles de números (dimensiones). La idea es la misma: cosas parecidas, vectores cercanos.
> - **Por qué importa.** Una búsqueda normal (`LIKE '%lenta%'`) solo encuentra palabras exactas. Una búsqueda por vectores encuentra cosas que **significan** lo mismo aunque usen otras palabras ("la laptop va muy lenta" ≈ "el equipo tarda mucho en responder").

Esta serie presenta **AI Vector Search**, una de las nuevas funciones de Oracle AI Database 26ai: qué es un vector, cómo se guarda con el tipo de dato **VECTOR** junto a los datos de negocio, cómo se generan y usan los **vector embeddings** para hacer búsquedas por similitud, cómo los **vector indexes** aceleran esas búsquedas y cómo escalarlas con RAC, Exadata, partitioning y sharding.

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
> - **Ejemplo.** La consulta real del curso está en [[#Consulta con AI Vector Search.]].

## VECTOR data type y embeddings.

El tipo de dato **VECTOR** guarda los vectores de IA al lado de los datos de negocio. Una vez dentro de la base, ella misma administra la búsqueda por similitud de forma muy rápida, y se pueden agregar índices para mejorar el rendimiento.

Hay dos caminos para tener los vectores:
- **Generarlos dentro de la base.**
	- Con la función **VECTOR_EMBEDDING**, que crea una representación matemática del significado del contenido: un documento, una imagen, un video o datos relacionales de las tablas.
- **Traerlos de fuera.**
	- Si el embedding ya se generó en otro sistema, se puede importar. El video menciona **DBMS_VECTOR.LOAD_ONNX_MODEL** para cargar el modelo de embeddings a la base indicando su estructura.

Con los vectores en la base, los desarrolladores pueden hacer búsquedas por similitud sobre datos de negocio estructurados (relacionados con otras tablas) o no estructurados (videos, imágenes).

> [!tip] Explicación simple con IA.
> El audio mezcla un poco dos cosas distintas que conviene separar:
> - **Traer vectores ya hechos.** Generaste los vectores con otro sistema (por ejemplo, un servicio de IA en la nube) y solo insertas los números en una columna `VECTOR`.
> - **Traer el modelo.** Cargas un **embedding model** en formato **ONNX** (un formato estándar para guardar modelos de IA) con `DBMS_VECTOR.LOAD_ONNX_MODEL`. Desde ahí, la base genera los vectores ella misma con `VECTOR_EMBEDDING`, sin mandar tus datos a ningún servicio externo.
>
> Ejemplo ilustrativo (verifica la sintaxis en la documentación de Oracle):
>
> ```sql
> -- Columna VECTOR junto a datos normales
> CREATE TABLE support_incidents (
>   incident_id     NUMBER PRIMARY KEY,
>   description     VARCHAR2(4000),
>   state_id        NUMBER,
>   incident_vector VECTOR
> );
>
> -- Generar el vector dentro de la base con un modelo ONNX ya cargado
> SELECT VECTOR_EMBEDDING(mi_modelo USING 'La laptop se reinicia sola' AS data)
> FROM dual;
> ```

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

## Consulta con AI Vector Search.

AI Vector Search permite combinar en una consulta la búsqueda en datos de negocio con la búsqueda en datos no estructurados. Ejemplo de la diapositiva: encontrar los **10 incidentes de soporte más parecidos** a uno de severidad 1, pero solo de clientes que viven en Georgia (GA). El incidente buscado es de una **Laptop Gen 32**: severidad 1, reinicio espontáneo, resuelto, con la actualización 42 del sistema operativo aplicada.

```sql
SELECT ...
FROM   Support_Incidents SI
WHERE  SI.state_id IN (SELECT state_id FROM state
                       WHERE  state_id = :state)
ORDER BY VECTOR_DISTANCE(incident_vector, :search_vector)
FETCH APPROXIMATE FIRST 10 ROWS ONLY;
```

Partes de la consulta:
- **WHERE.**
	- Limita el conjunto de datos con condiciones normales, en este caso el estado. En las aplicaciones se usan variables (`:state`) para reutilizar la misma consulta.
- **VECTOR_DISTANCE.**
	- Calcula la distancia entre el vector de cada incidente y el vector que se busca (`:search_vector`).
- **FETCH APPROXIMATE.**
	- Se agrega al `FETCH` para hacer una búsqueda por similitud aproximada y traer los vectores más cercanos.

La sintaxis se diseñó para parecerse a SQL con funciones integradas, así que los desarrolladores no tienen que aprender un lenguaje nuevo.

> [!tip] Explicación simple con IA.
> - **La consulta en español.** *"De los incidentes de clientes de este estado, ordénalos del más parecido al menos parecido a mi incidente y dame los 10 primeros, rápido aunque no sea 100% exacto."*
> - **`:search_vector`.** Es el vector (embedding) del incidente de la Laptop Gen 32. No es "severidad = 1" como filtro, sino el significado completo del incidente.
> - **Sin métrica.** `VECTOR_DISTANCE` no indica la métrica, así que usa la default, **COSINE**.
> - **Detalles de la diapositiva.** Tiene una coma de más después de `SI` (la quité aquí). Además, la subconsulta de `state` equivale a `SI.state_id = :state`; probablemente en la versión real filtra por el nombre del estado ("GA").
> - **`APPROXIMATE`.** Es lo que le permite a Oracle usar un **vector index**. Sin esa palabra hace una búsqueda exacta, comparando contra todas las filas.

## Vector indexes.

Un **vector index** es un índice creado sobre los vectores para hacer búsquedas por similitud mucho más rápidas, porque los vectores pueden representar una cantidad enorme de datos. Lo que aportan:
- **Búsqueda por similitud muy rápida.**
	- Es su función principal.
- **Hybrid search.**
	- Según la estructura del índice, la búsqueda se hace en memoria o por particiones.
- **RAG y LLM.**
	- Se integran con large language models y los datos de negocio.
- **Control de rendimiento.**
	- Son configurables, incluso con particionamiento: los vectores parecidos quedan en la misma partición y solo se busca en el índice más pequeño de esa partición.

### Approximate vector indexes.

Una **búsqueda exacta** de los top-K resultados es 100% precisa pero muy lenta. Los nuevos vector indexes sacrifican un poco de precisión a cambio de hasta **100x más velocidad**. Hay dos tipos:
- **Neighbor Partition Vector Index.**
	- Índice basado en particiones (por ejemplo, **IVF_FLAT**): los vectores se agrupan en particiones de tabla según su similitud y se crea un índice por partición. Escala a cualquier tamaño de datos (**scale-out**).
- **Neighbor Graph Vector Index.**
	- Índice basado en grafos (por ejemplo, **HNSW**): los vertices son vectores y los edges entre ellos representan similitud. Vive solo en memoria (**in-memory only**) y es el más rápido y preciso; se le considera el *"B+ tree index for vectors"*.

**Búsqueda con Neighbor Partition** (ejemplo de la diapositiva con datos en 2 dimensiones):
1. Se agrupan los vectores en particiones con el algoritmo **K-means** de **OML** (Oracle Machine Learning), con **K = 5**.
2. Se calcula la distancia del vector buscado (**query vector**) al centro (**centroid**) de cada partición.
3. Se identifican las dos particiones más cercanas.
4. Se calcula la distancia del vector buscado a todos los puntos de esas dos particiones (#1 y #3) para obtener los 5 más cercanos.

**Neighbor Graph (multi-layer in-memory graph index):**
- **Construcción.**
	- La capa más baja (**layer 0**) tiene todos los vectores; cada capa superior tiene cada vez menos, y los vectores se conectan por similitud.
- **Búsqueda.**
	- Empieza en la capa de arriba desde un **entry point**; encuentra el vecino más cercano siguiendo las conexiones de salida y baja a la siguiente capa. Repite hasta la capa 0, donde busca los puntos más cercanos y regresa los **top K** que pidió la consulta.

> [!tip] Explicación simple con IA.
> - **Por qué hace falta un índice.** Sin índice, para encontrar los 10 incidentes más parecidos Oracle tiene que medir la distancia contra **todas** las filas (fuerza bruta). Con millones de filas y vectores de cientos de números, eso es lentísimo.
> - **Neighbor Partition = biblioteca por secciones.** Primero decides qué 2 secciones se parecen más a lo que buscas (centroids) y solo revisas esos estantes. Es rápido, pero si el libro ideal estaba en una tercera sección, no lo ves. Por eso es **aproximado**.
> - **Neighbor Graph = Google Maps con zoom.** Arriba ves pocas ciudades (capa 3) y das saltos grandes; haces zoom a avenidas (capas 2 y 1) y al final a calles (capa 0, todos los puntos). Llegas rápido al lugar correcto sin revisar cada calle del país.
> - **Cuál usar.** Si los vectores caben en memoria, **Neighbor Graph** (más rápido y preciso). Si son demasiados, **Neighbor Partition**, que vive en disco y escala sin límite.

### Crear un vector index.

```sql
CREATE VECTOR INDEX photo_idx ON Customer(photo_vector)
ORGANIZATION [INMEMORY NEIGHBOR GRAPH | NEIGHBOR PARTITIONS]
DISTANCE EUCLIDEAN | COSINE_SIMILARITY | HAMMING ...
TARGET ACCURACY [<percent> | <Low Level Parameters such as efConstruction, nClusters, etc>]
```

Partes de la sentencia:
- **ORGANIZATION.**
	- Si los datos caben en memoria, se usa **INMEMORY NEIGHBOR GRAPH**; si no, **NEIGHBOR PARTITIONS**.
- **DISTANCE.**
	- Métrica con la que se calcula la distancia entre vectores.
- **TARGET ACCURACY.**
	- Precisión por defecto (**recall**) cuando se usa el índice. Es más fácil indicar un porcentaje que los parámetros del algoritmo: una calibración continua traduce ese porcentaje a parámetros de bajo nivel. Los especialistas pueden indicar esos parámetros directamente (por ejemplo `efConstruction` o `nClusters`).
	- A mayor precisión, más consumo de recursos y búsquedas un poco más lentas.

### Transacciones.

Los índices de AI Vector Search mantienen **consistencia transaccional** con la actividad **DML**: cuando se inserta, actualiza o borra un vector en la tabla, los índices se actualizan por detrás, sean de tipo partition o graph. Así las búsquedas siempre reflejan los datos actuales.

> [!tip] Explicación simple con IA.
> - **Target accuracy en números.** `TARGET ACCURACY 90` significa que, de los 10 resultados que daría una búsqueda exacta, el índice intenta acertar en unos 9. Subirlo a 99 da resultados casi perfectos, pero gasta más y tarda más. Es una perilla entre **velocidad** y **precisión**.
> - **Transacciones.** Si un cliente nuevo sube su foto (`INSERT`), en cuanto haces `COMMIT` ya aparece en las búsquedas por similitud, sin reconstruir el índice a mano. En sistemas con una base de vectores separada, ese "sincronizar" suele ser trabajo extra.

## Diseño y rendimiento a escala.

Para administrar el rendimiento de AI Vector Search con grandes volúmenes de datos, Oracle ofrece varias opciones:
- **RAC (Real Application Clusters).**
	- La base debe diseñarse para rendimiento; a veces funciona muy bien junto con partitioning. En búsquedas grandes, por ejemplo sobre un **Lakehouse**, se hace una búsqueda en paralelo a través de cada instancia del RAC, manteniendo la consistencia transaccional aunque se usen distintas instancias.
- **Exadata.**
	- En el sistema de ingeniería de Oracle, la búsqueda se descarga (**offload**) al almacenamiento **Exadata Smart Storage**, que la hace más rápida. Esto se maneja de forma transparente entre la base y Exadata.
- **Partitioning.**
	- Se particiona por atributos relacionales que agrupen bien los vectores, por ejemplo por **país**, e incluso se subparticiona. El vector index se crea sobre cada partición y subpartición, así que cada búsqueda revisa mucho menos datos. Es muy bueno para análisis.
- **Sharding.**
	- **Oracle Database Sharding** soporta por completo AI Vector Search. Es como partitioning, pero cada partición (**shard**) corre en su propia base, en distintas ubicaciones geográficas. El **sharding catalog** enruta las consultas y administra las operaciones.
	- Cada shard busca solo en su subconjunto de datos, lo que da velocidad, escalabilidad y cumplimiento de **soberanía de datos** (dónde deben residir por reglas de negocio). Los índices son independientes por shard: cada uno genera sus propios vectores e índices, sin una vista global que administrar.
- **Diseño distribuido con PDBs.**
	- Además de sharding, se puede distribuir con **application PDBs** o con **PDBs remotas** accedidas desde un solo lugar mediante **dblink**.

Como los vectores viven en Oracle Database, la **seguridad** de la base también los protege.

> [!tip] Explicación simple con IA.
> - **RAC = varias cocinas trabajando el mismo pedido.** Varios servidores (instancias) atacan la misma base al mismo tiempo, y la búsqueda se reparte entre ellos.
> - **Exadata offload = el almacén ya te entrega filtrado.** En lugar de subir todos los datos al servidor para compararlos, el propio almacenamiento hace parte del trabajo y solo regresa lo relevante.
> - **Partitioning = cajones por país.** Si un cliente de México busca incidentes parecidos, Oracle solo abre el cajón de México y su índice. No compara contra los vectores de Japón.
> - **Sharding = cajones en edificios distintos.** Las particiones están en bases separadas, incluso en otros países. Ayuda cuando la ley exige que los datos de clientes europeos se queden en Europa.
> - **Cómo elegir:**
> 	- **Partitioning.** Una base muy grande que quieres "cortar" para buscar menos.
> 	- **RAC.** Más potencia de cómputo sobre la misma base.
> 	- **Sharding.** Datos repartidos por geografía o por escala extrema.
> 	- **Exadata.** Una capa extra de rendimiento en el hardware.

## AI Vector Search highlights.

Resumen de la diapositiva final:
- **Generate.**
	- Generar vector embeddings con el modelo de IA que elijas.
- **Store.**
	- Guardar los vectores en columnas de tablas con el nuevo tipo de dato **VECTOR**.
- **Index.**
	- Crear **approximate vector indexes** sobre las columnas VECTOR.
- **Search.**
	- Hacer búsquedas aproximadas de forma eficiente usando los vector indexes y calculando la distancia con SQL.
- **Integration.**
	- Todo viene integrado en Oracle AI Database 26ai, junto con muchas otras funciones, para formar un sistema de IA completo para el negocio.

> [!tip] Conclusión resumen con IA.
> Para el examen, memoriza el flujo **Generate → Store → Index → Search → Integration** y qué va en cada paso:
> - **Vector.** Lista de números que representa el **significado** de un dato.
> - **Generate.** Un **embedding model** genera el vector a partir de texto, imágenes o video. Puede hacerse dentro de la base con **VECTOR_EMBEDDING** (importando un modelo **ONNX** con `DBMS_VECTOR.LOAD_ONNX_MODEL`) o fuera, para luego importar los vectores.
> - **Store.** En columnas de tipo **VECTOR**, junto a los datos de negocio.
> - **Para qué se usa.** **AI Vector Search** permite **similarity search**, **outlier search** y **RAG**.
> - **Cómo se mide.** Con `VECTOR_DISTANCE`, usando métricas como **COSINE** (default), **EUCLIDEAN** y **DOT**: entre más cerca, más parecidos.
> - **Search.** SQL normal: `WHERE` para los filtros de negocio, `ORDER BY VECTOR_DISTANCE(...)` y `FETCH APPROXIMATE FIRST n ROWS ONLY`.
> - **Index.** Cambian un poco de precisión por mucha velocidad:
> 	- **Neighbor Graph (HNSW).** En memoria, por capas, el más rápido y preciso.
> 	- **Neighbor Partition (IVF).** Clusters con K-means, revisa solo las particiones más cercanas, escala sin límite.
> - **Ajuste y consistencia.** `TARGET ACCURACY` fija la precisión en porcentaje, y los índices se mantienen consistentes con el DML.
> - **Escala.** **RAC** (búsqueda en paralelo entre instancias), **Exadata** (offload al almacenamiento), **partitioning** (un índice por partición, por ejemplo por país) y **sharding** (índices locales por shard, sin vista global; útil para soberanía de datos).
>
> Para verificar en la documentación de Oracle:
> - **Nombres de las métricas.** En `VECTOR_DISTANCE` se usa `COSINE`, pero la diapositiva del índice dice `COSINE_SIMILARITY`. Confirma también si existen `DOT`, `EUCLIDEAN_SQUARED`, `MANHATTAN` o `JACCARD`.
> - **Memoria del índice graph.** Dónde se reserva la memoria para el índice graph (parece ser el **vector memory pool**).
> - **Consistencia del índice graph.** Cómo mantiene la consistencia transaccional internamente.
> - **Partitioning con cada tipo de índice.** Qué tipo de vector index soporta índices locales por partición (en general se asocia más con Neighbor Partition / IVF).
