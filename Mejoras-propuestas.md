# Mejoras propuestas

1. **Externalizar la configuración del pool** (`maximumPoolSize`, `minimumIdle`) a `application.properties` en vez de dejarla como constante en el código, para poder ajustarla por ambiente sin recompilar.
2. **Ajustar `server.tomcat.threads.max`** de forma explícita y medir su efecto en `stress` — con 600 VUs el límite de 200 hilos por defecto de Tomcat pasa a ser el siguiente techo, ahora que la base de datos ya no lo es.
3. **Correr cada escenario más de una vez** antes de reportar una cifra final. La variabilidad observada en `load` (un pico aislado de 21.5s no reproducible, ver PERF-02) muestra que una sola corrida no es suficiente para caracterizar la cola de latencia con confianza.
4. **Separar cliente y servidor en máquinas distintas** (o contenedores con límites de recursos definidos) para que el generador de carga no compita por CPU con el servicio bajo prueba.
5. **Agregar alertas/gates en CI basados en `jvm.threads.live`**, no solo en p95/error rate — este taller mostró que el SLO de latencia puede cumplirse mientras el servidor ya está al borde de la saturación de recursos.
6. **Probar con una base de datos real** (Postgres en un contenedor, por ejemplo) en vez de H2 en memoria, para validar que el pool de conexiones se comporta igual de bien con latencia de red real.

## Reflexión final

**¿Qué métrica fue más sensible y por qué?** No fue p95 ni error rate — ambas se mantuvieron dentro del SLO en todo momento, incluso con el defecto presente. La métrica más reveladora fue `jvm.threads.live`, que pasó de 212–215 (saturado) a 24 tras el fix, una caída del ~89%, sin que el throughput bajara. La segunda más útil fue la *diferencia* entre el p95 del cliente y el p95 calculado del lado del servidor (~20ms de brecha antes del fix): un único número no lo hubiera mostrado, hizo falta comparar dos fuentes.

**¿Cuál fue el principal cuello de botella y cómo lo mitigaste?** `RegistryRepository.getConnection()` abría una conexión JDBC nueva en cada operación, sin pool, lo que saturaba el pool de hilos de Tomcat bajo 200 VUs concurrentes. Se mitigó introduciendo un `DataSource` respaldado por HikariCP (dependencia `spring-boot-starter-jdbc`), verificado con una comparación antes/después sobre los mismos escenarios (`load` y `stress`).

**¿Qué cambiarías del diseño para mejorar el rendimiento?** Externalizaría la configuración del pool de conexiones y del pool de hilos de Tomcat como propiedades ajustables por ambiente, agregaría gates de CI basados en uso de hilos (no solo en latencia/errores), y correría cada escenario más de una vez para tener un intervalo de confianza en vez de un solo dato — la variabilidad que encontramos en una corrida de `load` (PERF-02) hubiera pasado desapercibida con una sola medición.