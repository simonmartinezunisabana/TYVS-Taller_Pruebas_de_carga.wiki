# Conclusiones técnicas

## Hallazgos principales

1. **El cuello de botella real no era el throughput ni la CPU, era la gestión de conexiones JDBC.** `RegistryRepository` abría una conexión nueva por cada operación (`DriverManager.getConnection`), lo que bajo 200 VUs saturaba el pool de hilos de Tomcat (`jvm.threads.live` ≈ 212–215, contra un `maxThreads` por defecto de 200) sin que el trabajo de negocio en sí lo justificara.

2. **Los thresholds oficiales del SLO (p95/p99/error rate) no fueron suficientes para detectar el problema.** Todos los escenarios "pasaron" el gate automático de principio a fin — la saturación de hilos era invisible desde esa vista. Solo se hizo visible correlacionando el p95 del cliente (k6) contra el p95 calculado del lado del servidor (Actuator/Prometheus) y contra `jvm.threads.live`.

3. **El GC nunca fue el problema.** `jvm.gc.pause` se mantuvo con pausas máximas de 18–20 ms en todas las corridas, antes y después del fix — se descartó explícitamente como hipótesis con datos, no por intuición.

4. **La corrección con HikariCP fue efectiva y de bajo riesgo:** mismo comportamiento de negocio, mismo contrato de `RegistryRepository`, sin tocar `RegistryConfig`. Resultado medido: mismo o mayor throughput con ~89% menos hilos ocupados en `load`.

## Trade-offs

- **Tamaño del pool (`maximumPoolSize=30`)**: es un valor fijo elegido para este taller. En `stress` (600 VUs) el límite pasa a ser el pool de hilos de Tomcat, no la base de datos — subir el pool de conexiones más allá de cierto punto no ayudaría sin también ajustar `server.tomcat.threads.max`.
- **Ambiente no aislado**: cliente y servidor comparten máquina (ver "Riesgos" en el plan de pruebas), lo que probablemente infla algo la latencia observada bajo alta concurrencia. Las conclusiones sobre *magnitud* absoluta de mejora hay que tomarlas con esa reserva; la conclusión *cualitativa* (menos hilos, mismo o más throughput) es sólida porque se comparó siempre en las mismas condiciones de máquina.
- **H2 en memoria** no tiene latencia de red real como tendría Postgres/MySQL en otra instancia — el defecto del pool sería aún más severo en un ambiente con una base de datos remota.