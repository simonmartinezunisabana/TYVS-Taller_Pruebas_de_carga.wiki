# Plan de pruebas

## Alcance
Endpoint bajo prueba: `POST /register` del servicio `registraduria`.

**Request (JSON):**
​```json
{
  "name": "Ana",
  "id": 100,
  "age": 30,
  "gender": "FEMALE",
  "alive": true
}
​```

**Respuesta esperada:** `200 OK`, cuerpo de texto plano con el resultado de
negocio (`VALID` para un registro correcto y nuevo).

## SLA / SLO
| Métrica | Objetivo |
|---|---|
| p95 latencia | ≤ 300 ms |
| p99 latencia | ≤ 800 ms |
| Error rate (HTTP) | < 1% |
| Error de negocio (`register_failed`) | < 1% |
| Throughput base | ≥ 100 req/s (referencia) |

## Modelo de carga
Se usa modelo **cerrado** (VUs) para baseline/carga/estrés/picos/soak, y
modelo **abierto** (arrival rate) para el escenario `arrival`, que expresa el
SLO directamente en throughput. Ver detalle en la página "Modelos de carga".

## Datos de prueba
- `perf/data/persons.csv`: dataset simple para medir rendimiento puro
  (camino feliz).
- `perf/data/voters.csv`: dataset con columna `expected` que cubre las 6
  clases de equivalencia del dominio (`VALID`, `UNDERAGE`, `DEAD`,
  `INVALID_AGE`), usado para verificar resultado de negocio bajo carga.
- Cada VU/iteración genera un `id` único (`__VU * 1_000_000 + __ITER`) para
  evitar que la regla de unicidad contamine la medición.

## Ambiente
- Servicio `registraduria` corriendo localmente en `http://localhost:8080`
  (Spring Boot 2.7.18, JDK 21 compilando a release 17).
- Base de datos H2 en memoria (`jdbc:h2:mem:regdb`), vive mientras vive el
  proceso — se reinicia entre corridas para evitar contaminación por ids
  duplicados.
- Máquina: Intel Core i7-13620H (13th Gen), 16 GB RAM LPDDR5, Windows 11.
- Generador de carga: k6 v2.2.0, ejecutado en la misma máquina que el
  servicio (ambiente no aislado — limitación conocida, ver "Riesgos").

## Calentamiento (warmup)
El escenario `baseline` (20 VUs, 5 min) cumple también función de warmup
antes de correr `load`/`stress`.

## Monitoreo
Spring Boot Actuator expuesto en `/actuator/{health,metrics,prometheus}`:
`http.server.requests` (con percentiles), `jvm.threads.live`,
`jvm.gc.pause`. Se usa para comparar el p95 medido por el cliente (k6)
contra el p95 medido por el servidor y diagnosticar la causa raíz de
cualquier degradación (ver página "Resultados").

## Riesgos
- **Cliente y servidor comparten máquina**: el generador de carga (k6)
  compite por CPU con el servicio bajo prueba, lo que puede inflar
  artificialmente la latencia observada en escenarios de alta concurrencia
  (stress, load). Se documenta como limitación del ambiente, no como
  hallazgo del servicio.
- **Estado no se resetea solo**: la base H2 vive mientras vive el proceso;
  reejecutar un escenario sin reiniciar el servicio genera falsos
  `DUPLICATED`. Mitigación: reiniciar el servicio entre corridas, o usar
  `--env ID_BASE=<n>` para desplazar el rango de ids.
- **Sin rate limiting ni feature flags** en este servicio de laboratorio,
  por lo que no aplican esos riesgos típicos de APIs productivas.
- **Defecto conocido y deliberado**: `RegistryRepository` abre una conexión
  JDBC nueva por operación (sin pool). Es el cuello de botella esperado
  bajo carga — se investiga en la página "Resultados" y se corrige más
  adelante en el taller.