# Taller de Pruebas de Carga y Rendimiento — Registraduría

## Dominio del sistema
El sistema bajo prueba (`registraduria/`) es un servicio Spring Boot que expone
`POST /register`, encargado de registrar personas validando reglas de negocio:
edad (mayoría de edad, rango válido), estado vital (`alive`) y unicidad de `id`.
Responde `200 OK` con un cuerpo de texto que indica el resultado de negocio:
`VALID`, `UNDERAGE`, `DEAD`, `INVALID_AGE` o `DUPLICATED`. Persiste en una base
H2 en memoria mientras vive el proceso.

## Objetivos de rendimiento
- Caracterizar la capacidad del endpoint `POST /register` bajo distintos
  niveles de carga (baseline, carga esperada, estrés).
- Verificar que, bajo carga, el servicio no solo responde `200 OK` sino que
  sigue devolviendo el **resultado de negocio correcto** (ver `register_voter_k6.js`).
- Encontrar y diagnosticar el cuello de botella real del servicio mediante
  observabilidad (Actuator), no solo reportar el síntoma.
- Definir SLA/SLO claros y usarlos como gate automático en CI.
