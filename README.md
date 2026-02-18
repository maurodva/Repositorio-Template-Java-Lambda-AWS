# Repositorio-Template-Java-Lambda-AWS
prompt para crear template para Lambdas con Java 21

---

  PROMPT: Crear Repositorio Template --- Java Lambda AWS

  Crea un repositorio GitHub Template llamado `java-lambda-aws-template` que sirva

  como base reutilizable para proyectos serverless en Java sobre AWS Lambda.

  El template debe estar listo para clonar y, cambiando solo valores de configuración

  (groupId, artifactId, nombre del dominio, variables de entorno), arrancar un nuevo

  módulo sin tocar la infraestructura central.

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  STACK OBLIGATORIO (no negociable)

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  - Java 21 (LTS)

  - Maven con maven-shade-plugin (uber JAR, un solo artefacto para todas las funciones)

  - AWS Lambda Java Runtime (aws-lambda-java-core + aws-lambda-java-events)

  - AWS API Gateway --- tipo REST (APIGatewayProxyRequestEvent / APIGatewayProxyResponseEvent)

  - AWS SDK v2 --- Secrets Manager para credenciales de BD

  - PostgreSQL (Aurora RDS) --- JDBC puro con PreparedStatement, sin ORM

  - HikariCP 5.x --- pool de conexiones optimizado para Lambda

  - Jackson 2.x --- serialización JSON (ObjectMapper + JavaTimeModule)

  - Nimbus JOSE JWT --- validación de tokens RS256 emitidos por AWS Cognito

  - SLF4J + slf4j-simple --- logging (compatible con CloudWatch)

  - JUnit 5 + Mockito 5 --- pruebas unitarias

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ESTRUCTURA DE PAQUETES (replicar exactamente este patrón)

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  src/main/java/com/{empresa}/{modulo}/{dominio}/

  ├── handler/          ← Puntos de entrada Lambda (uno por operación/ruta)

  ├── service/          ← Lógica de negocio; coordina DAOs y transacciones

  ├── dao/              ← Acceso a datos: JDBC puro, PreparedStatement, mapeo de ResultSet

  ├── model/            ← Entidades de dominio y enums con método fromString()

  ├── dto/              ← Contratos de API (Request / Response / ApiResponse<T>)

  ├── exception/        ← Jerarquía de excepciones de negocio

  ├── config/           ← DatabaseConfig (HikariCP singleton) + SecretsManagerConfig

  └── util/             ← Validadores, JWT validator, Mappers con caché en memoria

  src/test/java/com/{empresa}/{modulo}/{dominio}/

  ├── handler/          ← Tests de handlers (mock del service)

  ├── service/          ← Tests de lógica de negocio (mock del DAO)

  ├── dao/              ← Tests de DAOs (H2 in-memory o mocks)

  └── util/             ← Tests de validadores y mappers

  events/               ← JSONs de eventos SAM para pruebas locales

    ├── 01-crear-entidad.json

    └── 02-editar-entidad.json

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ARCHIVOS QUE DEBE CONTENER EL TEMPLATE

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  1. pom.xml

     - groupId, artifactId y version parametrizados con comentarios TODO

     - Todas las dependencias del stack arriba con versiones en <properties>

     - maven-shade-plugin configurado (excluir META-INF/*.SF, *.DSA, *.RSA)

     - maven-surefire-plugin para JUnit 5

     - maven-compiler-plugin para Java 21

  2. Clases de infraestructura base (listas para usar, sin cambios):

     config/DatabaseConfig.java

     - Singleton HikariCP con:

       - autoCommit=false (control manual de transacciones)

       - maxPoolSize=5, minIdle=1 (optimizado para Lambda)

       - connectionTimeout=30s, idleTimeout=10min, maxLifetime=30min

       - cachePrepStmts=true

       - connectionTestQuery="SELECT 1"

     - Métodos estáticos: getConnection(), commit(conn), rollback(conn), closeConnection(conn)

     - Credenciales obtenidas desde SecretsManagerConfig, nunca hardcodeadas

     config/SecretsManagerConfig.java

     - Carga el secret de AWS Secrets Manager (nombre configurable via env var SECRET_NAME)

     - Caché en memoria durante el lifecycle de la Lambda (static field)

     - Retorna Map<String, String> con las claves del secret JSON

     util/JwtValidator.java

     - Valida tokens RS256 de AWS Cognito usando Nimbus JOSE JWT

     - Lee COGNITO_USER_POOL_ID, COGNITO_APP_CLIENT_ID, COGNITO_REGION desde env vars

     - Singleton: inicializa RemoteJWKSet una sola vez (campo static)

     - Valida: firma, expiración, issuer, audience/client_id

     - Método: validarAuthorizationHeader(String header) → UsuarioAutenticado

     - Extrae claims custom: custom:clienteId, custom:tipoCliente, custom:rol

     dto/ApiResponse.java

     - Clase genérica ApiResponse<T> con @JsonInclude(NON_NULL)

     - Campos: success (boolean), mensaje, codigoError, data (T), camposInvalidos

     - Factory methods estáticos: success(mensaje, data), error(mensaje, codigo), error(mensaje, codigo, camposInvalidos)

     exception/BaseException.java (clase abstracta)

     - Extiende Exception

     - Campos: codigoError (String), httpStatusCode (int)

     - Constructor(mensaje, codigoError, httpStatusCode) y con Throwable causa

  3. Clases de ejemplo (renombrables, ilustran los patrones):

     model/Entidad.java

     - POJO plano con campos estándar de auditoría:

       id (Long), creadoPor (Long), actualizadoPor (Long),

       fechaCreacion (LocalDateTime), fechaActualizacion (LocalDateTime)

     model/EstadoEntidad.java (enum)

     - Valores: ACTIVO, INACTIVO, SUSPENDIDO

     - Campo 'valor' (String DB-friendly)

     - Método estático fromString(String) con IllegalArgumentException descriptivo

     dao/EntidadDao.java

     - findById(Connection, Long) → Optional<Entidad>

     - insert(Connection, Entidad) → Entidad (usa RETURNING para obtener id generado)

     - update(Connection, Entidad) → int (rows affected)

     - updateEstado(Connection, Long id, EstadoEntidad, Long usuarioId) → int

     - mapResultSetToEntidad(ResultSet) → Entidad (método privado)

     - Manejo correcto de null con rs.wasNull() para campos BIGINT nullables

     service/EntidadService.java

     - Un método por operación de negocio

     - Patrón: obtener conexión → try { lógica + commit } catch(SQLException) { rollback; throw } finally { close }

     - Lanza excepciones de dominio, nunca SQLException cruda hacia el handler

     handler/CrearEntidadHandler.java (handler de referencia, COMPLETO)

     - Implementa RequestHandler<APIGatewayProxyRequestEvent, APIGatewayProxyResponseEvent>

     - Flujo exacto:

       1. Leer header Authorization → validar JWT → verificar rol

       2. Deserializar body con ObjectMapper

       3. Llamar service

       4. Devolver ApiResponse serializado

     - Manejo de excepciones ordenado por especificidad:

       TokenInvalidoException → 401

       AccesoDenegadoException → 403

       DatosInvalidosException → 400 (incluye camposInvalidos)

       BaseException → usa su propio httpStatusCode

       Exception (catch-all) → 500 con mensaje genérico

     - Headers CORS en todas las respuestas:

       Content-Type: application/json

       Access-Control-Allow-Origin: *

       Access-Control-Allow-Methods: (método del handler)

       Access-Control-Allow-Headers: Content-Type,Authorization

     - Logger SLF4J: log al inicio con requestId, log al éxito con entityId, warn en 4xx, error en 5xx

  4. Archivos de configuración y CI/CD:

     .gitignore

     - target/, *.jar, .env, *.env, .DS_Store, .idea/, *.iml, .vscode/

     - *.class, *.log

     .github/workflows/build.yml

     - Trigger: push a main y pull_request a main

     - Job: checkout → setup-java (Java 21, Temurin) → mvn verify

     - Opcional: subir JAR como artefacto del workflow

     .github/workflows/deploy.yml (deshabilitado por defecto, con comentarios)

     - Muestra cómo usar aws-actions/configure-aws-credentials

     - Muestra cómo hacer aws lambda update-function-code con el uber JAR

     template.env.example

     - Lista todas las variables de entorno necesarias con descripción:

       DB_HOST, DB_PORT, DB_NAME, DB_SCHEMA

       SECRET_NAME (nombre del secret en Secrets Manager)

       COGNITO_USER_POOL_ID, COGNITO_APP_CLIENT_ID, COGNITO_REGION

       JAVA_TOOL_OPTIONS=-XX:+TieredCompilation -XX:TieredStopAtLevel=1 (cold start)

     build.sh / build.bat

     - mvn clean package -DskipTests

     - Mensaje al final indicando dónde está el JAR

     CLAUDE.md (instrucciones para Claude Code en este proyecto)

     - Comandos de build y test

     - Descripción de la arquitectura en capas

     - Variables de entorno requeridas

     - Cómo agregar un nuevo handler (pasos)

     - Cómo agregar un nuevo DAO (pasos)

  5. Documentación:

     README.md

     - Descripción del template y cuándo usarlo

     - Prerrequisitos (Java 21, Maven, AWS CLI, SAM CLI)

     - Guía "Usar este template" (botón Use this template en GitHub)

     - Checklist de personalización post-clone (busca TODO en el código)

     - Comandos de build, test y prueba local con SAM

     - Variables de entorno con tabla: Variable | Descripción | Ejemplo

     - Estructura de carpetas comentada

     - Formato de respuesta API estándar con ejemplo JSON

     ARCHITECTURE.md

     - Diagrama ASCII de la arquitectura (Cliente → API GW → Lambda → Service → DAO → RDS)

     - Explicación de cada capa con responsabilidades

     - Diagrama de la jerarquía de excepciones

     - Notas sobre manejo de transacciones JDBC manual

     - Guía de pool de conexiones HikariCP en contexto Lambda

     database/schema.sql

     - DDL de tabla de ejemplo con: id BIGSERIAL PK, campos de negocio, estado VARCHAR CHECK,

       creado_por BIGINT, actualizado_por BIGINT, fecha_creacion TIMESTAMP DEFAULT NOW(),

       fecha_actualizacion TIMESTAMP

     - Índices recomendados (estado, foreign keys)

     - Datos de seed de ejemplo

     database/queries.sql

     - Consultas de verificación y troubleshooting

     - Queries de monitoreo (conexiones activas, tamaño de tablas)

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  CONVENCIONES DE CÓDIGO (aplicar en todo el template)

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  - Logger: private static final Logger logger = LoggerFactory.getLogger(MiClase.class)

  - No usar System.out.println en ningún lugar

  - Nunca capturar Exception genérica en service/dao, solo en el handler

  - PreparedStatement siempre en try-with-resources

  - Nunca concatenar strings en SQL (evitar SQL injection)

  - Campos opcionales en DTOs con @JsonInclude(NON_NULL) --- omitir si null en la respuesta

  - Enums con método fromString() que lanza IllegalArgumentException descriptivo

  - Singleton usando campo static private + synchronized (no Spring, no DI frameworks)

  - Constantes de strings repetidos como private static final en la misma clase

  - Auditoría: todo INSERT registra creado_por + fecha_creacion; todo UPDATE registra actualizado_por + fecha_actualizacion

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  MARCADORES TODO PARA PERSONALIZACIÓN POST-CLONE

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Incluye comentarios // TODO: en los puntos exactos que se deben cambiar:

  - pom.xml: groupId, artifactId, description, mainClass del shade plugin

  - DatabaseConfig: DB_HOST, DB_PORT, SCHEMA

  - SecretsManagerConfig: nombre del secret (SECRET_NAME env var)

  - JwtValidator: claims custom según el proyecto

  - package declarations: com.{empresa}.{modulo}.{dominio}

  - handler/CrearEntidadHandler: método HTTP y ruta en los CORS headers

  - events/*.json: valores de ejemplo en el body y el Authorization header

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  CONFIGURACIÓN DE GITHUB TEMPLATE

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  El README debe incluir instrucciones para:

  1. Ir a Settings del repo en GitHub → marcar "Template repository"

  2. Usar el botón "Use this template" → "Create a new repository"

  3. Clonar el nuevo repo y ejecutar el checklist de personalización

  4. Los archivos .github/workflows/ se copian al nuevo repo automáticamente

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  RESTRICCIONES (lo que NO debe incluir)

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  - Sin Spring Boot, Quarkus ni Micronaut (overhead de arranque inaceptable en Lambda)

  - Sin Hibernate/JPA (JDBC puro intencional)

  - Sin Lombok (clases explícitas, más legibles en contexto de onboarding)

  - Sin valores hardcodeados de infraestructura (hosts, ARNs, IDs de Cognito)

  - Sin archivos .env commiteados (solo template.env.example)

  - Sin lógica de negocio específica de ningún dominio (todo debe ser genérico/ejemplo)

    ---

  Cómo usar este prompt:

  1. Pégalo directamente en una nueva conversación con Claude (Sonnet o Opus).

  2. Si quieres un módulo específico en lugar de uno genérico, agrega al final: "El dominio de negocio es [tu dominio], las entidades

  principales son [X, Y, Z] y los endpoints son [lista]."

  3. Pide que genere los archivos uno por uno en orden: primero pom.xml, luego la capa config/, luego exception/, luego dto/, y así

  sucesivamente, para mantener el contexto limpio.

  4. Una vez generado, en GitHub: Settings → Check "Template repository".
