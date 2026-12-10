# turso-jdbc

Driver JDBC en **Java puro** para Turso Cloud sobre el protocolo *SQL over HTTP v3* (`/v3/pipeline` y `/v3/cursor`, con streaming NDJSON). Sin JNI, sin binarios por plataforma y sin dependencias de runtime.

```
Java 21+  ·  sin dependencias  ·  Hikari  ·  JdbcClient  ·  JPA/Hibernate
```

## Qué resuelve

- Un jar que funciona en Windows, macOS, Linux y ARM (no hay `.so` ni `.dll`).
- Integración real con Spring Boot: `DataSource`, `JdbcTemplate`/`JdbcClient`, `@Transactional`, `spring.sql.init` y Actuator.
- `ResultSet` en streaming con `/v3/cursor` (sin bufferizar filas).
- Transacciones, savepoints y `executeBatch` atómico en un solo round-trip.
- `getGeneratedKeys` desde `last_insert_rowid` (identidad de Hibernate).
- Tokens por conexión (multi-tenant) vía `Properties` o `DataSource`.

## Instalación

```bash
mvn install
```

```xml
<dependency>
  <groupId>io.turso</groupId>
  <artifactId>turso-jdbc</artifactId>
  <version>0.1.0-SNAPSHOT</version>
</dependency>
```

## Uso

```java
Properties props = new Properties();
props.setProperty("authToken", System.getenv("TURSO_TOKEN"));

try (Connection cn = DriverManager.getConnection(
        "jdbc:turso:libsql://tu-db-tu-org.turso.io", props);
     PreparedStatement ps = cn.prepareStatement("select * from app_note")) {
    try (ResultSet rs = ps.executeQuery()) {
        while (rs.next()) {
            System.out.println(rs.getString("title"));
        }
    }
}
```

## Arquitectura

```
turso-jdbc/
  protocol/   Json (sin dependencias), Values, Session (baton/base_url/retry),
              CursorStream (NDJSON incremental), Conditions, errores
  jdbc/       Driver, DataSource, Connection, Statement, PreparedStatement,
              ResultSet (+ metadata), Savepoint
  base/       stubs generados por tools/GenStubs.java (no editar)
```

Decisiones clave:

- Un `HttpClient` compartido por pool, con HTTP/1.1 keep-alive.
- Se conserva el `baton` del servidor y se reutiliza; si expira en autocommit, se reintenta una vez.
- `executeQuery`/`execute` usan `/v3/cursor`; `executeUpdate` usa `/v3/pipeline`.
- `setAutoCommit(false)` hace `BEGIN` perezoso con la primera sentencia.
- `executeBatch` usa `batch` con `BEGIN`/`COMMIT`/`ROLLBACK` condicionales.

## Pruebas

```bash
# unitarias (sin red)
mvn -pl turso-jdbc test

# integración real (opt-in)
TURSO_IT=true TURSO_URL=libsql://... TURSO_TOKEN=... mvn verify
```

Los tests de integración se saltan solos si faltan las variables. `examples/spring-demo` demuestra JdbcClient, JPA con identidad, `@Transactional` y batch.

### Importar una base SQLite real

`tools/export_sqlite.py` vuelca un archivo SQLite (schema + filas, blob en base64) y `CierreImportIT` lo carga en la base Turso configurada y verifica filas y SHA-256.

```bash
python tools/export_sqlite.py cierre.db /tmp/cierre-dump.json
export TURSO_URL=libsql://... TURSO_TOKEN=... CIERRE_DUMP=/tmp/cierre-dump.json
mvn -pl turso-jdbc verify -Dit.test=CierreImportIT
```

> El test hace `DROP TABLE` de las tablas del dump en la base destino. Para respaldar un SQLite en modo WAL usa la API de backup (`sqlite3.Connection.backup`), no una copia del archivo.

## Límites

| Límite | Detalle |
| --- | --- |
| Dialecto SQLite | Sin esquemas, secuencias, arrays, `FOR UPDATE`, XA ni stored procedures. `user_version`, `journal_mode` y `busy_timeout` no los soporta el servidor. |
| Metadata JDBC parcial | `getTables`/`getColumns`/`getPrimaryKeys` devuelven vacío; no uses `hbm2ddl.validate` por metadata. |
| Solo motor Turso v3 | Bases libSQL legacy (solo `/v2/pipeline`) no están soportadas. |

## Fuera de alcance

Sync/embedded replicas, R2DBC/reactivo, XA, `ResultSet` actualizable, motor de migraciones propio y publicación en Maven Central.
