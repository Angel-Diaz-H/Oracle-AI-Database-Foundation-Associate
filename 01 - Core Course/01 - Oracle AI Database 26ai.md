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
