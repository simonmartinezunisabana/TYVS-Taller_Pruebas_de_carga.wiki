# Resultados

## Matriz de pruebas de rendimiento

| Escenario | Modelo de carga | Duración | SLO evaluado | Resultado | Artefacto |
|---|---|---|---|---|---|
| Baseline | Cerrado, 20 VUs constantes | 5 min | p95<300ms, p99<800ms, error<1% | **Cumple** (p95=3.6ms, error=0%) | `perf/results/summary-baseline.json` |
| Carga (load) | Cerrado, rampa 0→200→0 VUs | 14 min | p95<300ms, p99<800ms, error<1% | **Cumple** (p95=26.4ms, error=0.0003%) | `perf/results/summary-load.json` |
| Estrés (stress) | Cerrado, rampa 200→600→0 VUs | 10 min | p95<300ms, p99<800ms, error<1% | **Cumple** (p95=43.1ms, error=0.0007%) | `perf/results/summary-stress.json` |
| Picos (spike) | Cerrado, 50→300→50→0 VUs | 4 min | p95<300ms, error<1% | **Cumple** (p95=21.9ms, error=0%) | `perf/results/summary-spike.json` |
| Verificación de negocio | Cerrado, 20 VUs (voters) | 5 min | register_failed<1% | **Cumple** (0 resultados de negocio incorrectos en 58,880 peticiones) | `perf/results/summary-voters-baseline.json` |

Todos los escenarios cumplieron los thresholds oficiales del taller. Los valores de `load` y `stress` en esta tabla son **después** de la corrección de `defectos.md` (PERF-01); ver más abajo la comparación antes/después.

## Cliente (k6) vs. servidor (Actuator) — diagnóstico de causa raíz

En `load` (200 VUs, sin el fix), el cliente medía p95=28.8ms pero el servidor (calculado del histograma de `/actuator/prometheus`) medía solo ~8.8ms — una brecha de ~20ms invisible al timer de Spring. `jvm.gc.pause` (máx. 18ms) descartó al GC como causa. `jvm.threads.live` se mantuvo en 212–215, prácticamente el límite por defecto de Tomcat (`maxThreads=200`), aun para un trabajo de negocio trivial. Esto apuntó directamente a `RegistryRepository.getConnection()`, que abría una conexión JDBC nueva en cada operación sin pool — ver el defecto **PERF-01** en `defectos.md` para el detalle completo.

## Comparación antes/después de la corrección (HikariCP)

| Escenario | Métrica | Antes | Después | Cambio |
|---|---|---|---|---|
| Load (200 VUs) | Throughput | 11,455 req/s | 14,116 req/s | **+23.2%** |
| Load (200 VUs) | p95 (cliente) | 28.8 ms | 26.4 ms | **-8.3%** |
| Load (200 VUs) | `jvm.threads.live` | 212–215 | 24 | **-88.8%** |
| Load (200 VUs) | Latencia máx. (servidor) | 752 ms | 189 ms | **-74.9%** |
| Stress (600 VUs) | Throughput | 13,951 req/s | 15,019 req/s | **+7.7%** |
| Stress (600 VUs) | p95 (cliente) | 51.7 ms | 43.1 ms | **-16.6%** |

La mejora es más marcada en `load` que en `stress` porque a 200 VUs la concurrencia coincidía casi exactamente con el límite de hilos de Tomcat (`maxThreads=200`); a 600 VUs ese límite de hilos —no ya la base de datos— pasa a ser el techo, así que el pool de conexiones ayuda pero no elimina la saturación de hilos en ese régimen.

## Hallazgo adicional: variabilidad entre corridas

Una primera corrida de `load` registró un pico aislado de 21.5s de latencia máxima que no se repitió en corridas posteriores en las mismas condiciones (882ms). Se documentó como **PERF-02** (cerrado, no reproducible) — probablemente warm-up de JIT tras el reinicio del servicio. Lección del taller: no sacar conclusiones sobre cola de latencia (tail latency) a partir de una sola corrida.