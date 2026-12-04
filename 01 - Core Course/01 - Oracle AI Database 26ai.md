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
