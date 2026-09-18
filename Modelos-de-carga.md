# Modelos de carga: VUs vs RPS, open vs closed

## VUs (usuarios concurrentes) vs RPS (peticiones por segundo)
- **VUs**: cantidad de "hilos virtuales" que ejecutan iteraciones en bucle.
  Útil cuando el negocio se modela como usuarios concurrentes.
- **RPS**: tasa de llegada de peticiones, independiente de cuántos VUs haga
  falta para sostenerla. Útil cuando el SLO se expresa en throughput.

## Modelo cerrado (closed) vs abierto (open)
- **Cerrado**: se fija el número de VUs; el throughput resultante depende de
  qué tan rápido responde el sistema. Si el sistema se degrada, el modelo
  cerrado le envía **menos** carga justo cuando debería enviarle más —
  esconde el problema en vez de exponerlo.
- **Abierto**: se fija la tasa de llegada (req/s) y la cola crece si el
  sistema no da abasto — así se comporta el tráfico real de usuarios.

En este taller, todos los escenarios de `register_person_k6.js` y la mayoría
de `register_voter_k6.js` usan modelo **cerrado** (`constant-vus` /
`ramping-vus`). El escenario `arrival` de `register_voter_k6.js` usa modelo
**abierto** (`constant-arrival-rate`, 100 req/s) y se compara explícitamente
contra `baseline` para evidenciar la diferencia.