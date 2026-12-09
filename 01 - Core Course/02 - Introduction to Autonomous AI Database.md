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

---

# Creating an Autonomous AI Database.

**Conceptos clave.**
`OCI Console`, `Serverless`, `PDB`, `Container database`, `RAC`, `Exadata`, `Compute auto scaling`, `Developer database`, `Always Free`, `ECPU`, `Compartment`, `Workload type`, `Automatic backups`, `Retention lock`, `Network access`, `VCN`, `Private endpoint`, `mTLS`, `Encryption key`, `Maintenance (Regular / Early)`, `Character set`.

> [!tip] Explicación inicial con IA.
> Este video es la parte práctica: cómo crear una Autonomous AI Database **serverless** desde la consola de OCI. Casi todo el formulario son decisiones de tres tipos:
> - **Qué es.** Nombre, compartment y tipo de carga de trabajo.
> - **Cuánto recurso tiene.** CPUs, almacenamiento, auto scaling y respaldos.
> - **Quién y cómo entra.** Contraseña de ADMIN, red y cifrado.
>
> Lo demás (parches, respaldos, alta disponibilidad) lo hace Oracle. Si ya creaste tu base, como `ORADBLEARN`, este video explica qué significa cada opción que elegiste.

## Qué pasa por detrás.

Al crear una Autonomous AI Database serverless:
- **PDB automática.**
	- Se agrega automáticamente una **pluggable database (PDB)** a un **container database** dentro de la infraestructura de Oracle.
- **Segura y escalable.**
	- Es una base cifrada, escalable con **RAC** y que corre sobre sistemas **Exadata**.
- **Servicios automáticos.**
	- Como los respaldos automáticos, con políticas que puedes ajustar.
- **Pago por uso.**
	- Puedes subir o bajar recursos a mano, o usar el **auto scaling**, que aumenta los recursos según la demanda **hasta 3 veces** lo configurado y los reduce cuando baja.

> [!tip] Explicación simple con IA.
> - **Tu base es una PDB.** Oracle tiene un gran **container database (CDB)** en Exadata y tu base es una **PDB** "enchufada" a ese contenedor, junto a las de otros clientes, pero aislada y cifrada. Por eso el **Database name** que eliges es el nombre de tu PDB. Esto conecta con lo que se vio en 12c, cuando nacieron las PDBs.
> - **Auto scaling con un ejemplo.** Si configuras 2 ECPUs con auto scaling, en un pico (cierre de mes) la base puede usar hasta 6 ECPUs sin que hagas nada, y cuando baja la carga vuelve a 2. Pagas por lo que realmente usó.
> - **ECPU.** Es la unidad de cómputo que usa hoy Autonomous AI Database para cobrar CPU (antes se usaban **OCPUs**). Verifica la equivalencia exacta en la documentación de Oracle.

## Crear la base desde la consola.

Cómo llegar:
- **Desde el Home.**
	- En la sección **Build** hay accesos rápidos para crear una base transaccional (**ATP**) o una **Lakehouse**.
- **Desde el menú.**
	- Menú de hamburguesa → **Oracle AI Database** → **Autonomous AI Databases**.

En la página principal se elige el **compartment** (por defecto, el del usuario con que entraste), se ven las bases ya creadas con su **workload type** y se puede filtrar por estado. Desde ahí se da clic en **Create Autonomous AI Database**.

Secciones del formulario **Create Autonomous AI Database Serverless**:
- **Datos básicos.**
	- **Display name** (nombre visible), **Database name** (el nombre de la PDB), **compartment** y **workload type**: Lakehouse, Transaction Processing, JSON o APEX.
- **Database configuration.**
	- **Developer database**: forma prediseñada, de bajo costo, para desarrollo y pruebas.
	- Versión de la base, número de CPUs, **compute auto scaling** (hasta 3 veces), almacenamiento y si quieres **storage auto scaling**.
- **Backups (Advanced options).**
	- **Automatic backup**, el periodo de **retention** y si usas **retention lock**. Oracle administra los respaldos y los borra al terminar la retención; su almacenamiento es aparte del de la base y **se cobra adicional**.
- **Administrator credentials.**
	- La contraseña del usuario administrador que se conectará a la base.
- **Network access.**
	- **Secure access from everywhere** (IP pública, acceso desde cualquier lugar de forma segura), **secure access from allowed IPs and VCNs only**, o acceso solo desde una **VCN** de OCI. Se puede cambiar después.
- **Contacts.**
	- Correos que reciben avisos y notificaciones de la base.
- **Encryption (Advanced options).**
	- Llaves administradas por Oracle, o llaves propias (**customer-managed keys**) que tú creas, administras y rotas.
- **Maintenance.**
	- **Regular**: los parches se aplican en el calendario normal. **Early**: se aplican antes del periodo normal, pensado para probar que todo funcione.
- **Management.**
	- **Character set** y **national character set** de la base.

Al terminar se pasa a la página de monitoreo, donde se ve el estado de la creación. Cuando el estado se pone en **verde**, la base está lista para usarse.

> [!example] Mi práctica en OCI.
> Creé la base **ORADBLEARN** en la región **Mexico Northeast (Monterrey)**:
> - **Configuración.** Workload type **Transaction Processing**, versión **26ai**, con **Developer** activado: **4 ECPU** y **20 GB** fijos, sin auto scaling.
> - **Red.** **Secure access from everywhere**.
> - **Estado.** Pasó de **Provisioning** (naranja) a **Available** (verde) en unos minutos.
> - **Página de la base.** Ya creada, muestra **Database actions**, **Database connection**, **Performance Hub** y pestañas como **Backups**, **Disaster recovery**, **Refreshable clones**, **Security** y **Monitoring**. La retención de respaldos automáticos quedó en **60 días**.

> [!tip] Detalles que no dijeron, con IA.
> **Lo que la consola actual muestra y el video no:**
> - **Vector Database.** La consola tiene un quinto **workload type**, además de Lakehouse, Transaction Processing, JSON y APEX, pensado para cargas de búsqueda vectorial. Es lo visto en AI Vector Search.
> - **Always Free.** Un interruptor aparte de Developer: bases gratis con recursos pequeños, para siempre. Por lo general se detienen si no se usan por un tiempo. Verifica los límites actuales (cuántas por cuenta, CPU, almacenamiento).
> - **Developer contra Always Free.** **Developer** es de bajo costo, con forma fija (en tu caso 4 ECPU / 20 GB) y se puede convertir en una base de pago con **Upgrade instance to full paid service**. **Always Free** no cuesta nada, pero es más limitada.
> - **Private endpoint access only.** Es la tercera opción de red: la base no tiene IP pública y solo se llega desde dentro de una VCN (por ejemplo, desde una VM o con VPN). Es lo más seguro para producción.
> - **mTLS (mutual TLS).** Si se exige, para conectarte necesitas descargar el **wallet** (un archivo con certificados) desde **Database connection**. Sin mTLS te conectas solo con usuario y contraseña por TLS, pero Oracle normalmente pide restringir el acceso por IP o private endpoint.
> - **Save as stack.** Guarda la configuración como plantilla de **Terraform** en **Resource Manager**, para volver a crear la misma base con código.
>
> **Términos que el video da por sabidos:**
> - **Compartment.** Una "carpeta" lógica de OCI para organizar recursos y permisos. Tu compartment raíz (root) es tu tenancy.
> - **VCN (Virtual Cloud Network).** Tu red privada dentro de OCI, como la red interna de una oficina pero en la nube.
> - **Display name contra Database name.** El display name es solo la etiqueta en la consola y se puede repetir; el database name es el nombre real de la PDB y debe ser único en la región.
> - **Usuario ADMIN.** La contraseña que pones es la del usuario **ADMIN**, el administrador de tu base. Guárdala bien.
>
> **Respaldos con más detalle:**
> - **Retención.** La consola permite elegir cuántos días guardar los respaldos (en tu caso, 60). Más días significa más almacenamiento cobrado aparte.
> - **Retention lock.** Impide acortar la retención o borrar respaldos antes de tiempo. Sirve contra errores o ataques como ransomware.
>
> **Cifrado:**
> - **Oracle-managed keys.** La opción cómoda.
> - **Customer-managed keys.** Se guardan en **OCI Vault**. Se usan cuando una auditoría o una regulación exige que la empresa controle sus llaves. Si borras la llave, pierdes acceso a los datos.
>
> **Character set.** El default suele ser **AL32UTF8** (Unicode), que soporta acentos, ñ y emojis. Casi nunca conviene cambiarlo.
>
> **Pestañas de la base ya creada:**
> - **Database actions.** Abre las herramientas web: SQL Worksheet, Data Load, APEX y más. Seguramente es lo que se ve en la sección 03.
> - **Performance Hub.** Monitorea sesiones, consultas lentas y uso de CPU en tiempo real.
> - **Disaster recovery.** Crea copias de respaldo (**peer databases**) en otro **availability domain** (local) o en otra región (**cross-region**).
> - **Refreshable clones.** Copias de la base que se actualizan desde la original; sirven, por ejemplo, para reportes sin cargar producción.

> [!tip] Conclusión resumen con IA.
> Para el examen:
> - **Qué se crea.** Una **PDB** dentro de un container database en **Exadata**, cifrada y escalable con RAC.
> - **Dónde se crea.** En la consola de OCI: Oracle AI Database → Autonomous AI Databases → **Create Autonomous AI Database**.
> - **Datos clave del formulario:**
> 	- **Nombres.** Display name y database name (la PDB).
> 	- **Ubicación y tipo.** Compartment y workload type (Lakehouse, Transaction Processing, JSON, APEX).
> 	- **Recursos.** CPUs y almacenamiento, con auto scaling de **hasta 3x CPU**.
> 	- **Respaldos.** Automáticos, con su almacenamiento **cobrado aparte**.
> 	- **Acceso.** Contraseña de ADMIN y red: everywhere, allowed IPs/VCNs o private endpoint.
> 	- **Seguridad y mantenimiento.** Llaves de Oracle o propias, y parches **Regular** o **Early** (antes, para probar).
> - **Developer database.** Bajo costo y forma fija, para desarrollo y pruebas.
