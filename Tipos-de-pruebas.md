# Tipos de pruebas de rendimiento

| Tipo | Objetivo | Duración típica | Script/escenario |
|---|---|---|---|
| Smoke | Validar que el entorno responde antes de una corrida larga | 1–2 min | `--duration 60s --vus 20` |
| Baseline | Línea base sin carga significativa, para comparar | 5 min | `SCENARIO=baseline` |
| Carga (Load) | Comportamiento bajo demanda esperada (0→200 VUs) | 14 min | `SCENARIO=load` |
| Estrés (Stress) | Encontrar el punto de saturación (200→600 VUs) | 10 min | `SCENARIO=stress` |
| Picos (Spike) | Elasticidad ante subidas bruscas (50→300→50 VUs) | 4 min | `SCENARIO=spike` |
| Resistencia (Soak) | Fugas de memoria / degradación por GC (100 VUs sostenidos) | 2 h | `SCENARIO=soak` |
| Regresión | Comparar dos builds bajo la misma carga | 5 min | `SCENARIO=regression` |
| Arrival (tasa abierta) | SLO expresado en throughput (100 req/s) | 5 min | `SCENARIO=arrival` (solo `register_voter_k6.js`) |