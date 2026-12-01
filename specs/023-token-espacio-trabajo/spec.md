# Spec 023 — Despliegue con token de espacio de trabajo

Fecha: 2026-11-26. Estado: aprobada por la solicitud del usuario («con el token y la versión gratuita»).

## Problema

Railway exige verificar la cuenta para crear tokens de proyecto, y la verificación es automática según la antigüedad y la actividad de la cuenta de GitHub; no se puede hacer a mano. La cuenta del equipo no la pasó, pero sí permite crear **tokens de espacio de trabajo** (`RAILWAY_API_TOKEN`). Los workflows `ci.yml` (job `deploy`) y `seed.yml` usaban `RAILWAY_TOKEN` (token de proyecto).

## Cambio

- `ci.yml` y `seed.yml` autentican con `RAILWAY_API_TOKEN` y enlazan el proyecto antes de usar la CLI: `railway link --project $RAILWAY_PROJECT_ID --environment production --service $RAILWAY_SERVICE`.
- Secretos y variables de GitHub: secreto `RAILWAY_API_TOKEN`; variables `RAILWAY_PROJECT_ID`, `RAILWAY_SERVICE` y `API_URL`. Deja de usarse `RAILWAY_TOKEN`.
- Sin cambios en la API ni en el pre-deploy.

## Criterios de aceptación

| ID    | Criterio                                                                                                      |
| ----- | ------------------------------------------------------------------------------------------------------------- |
| CA-01 | Los dos workflows son YAML válidos y ya no mencionan `RAILWAY_TOKEN`.                                         |
| CA-02 | Un push a `main` con el token cargado enlaza, despliega y pasa el smoke test (verificación manual, run real). |
| CA-03 | El workflow del seed enlaza, pone la bandera, redespliega y la deja en `false` (verificación manual).         |

## Riesgo abierto

Hay reportes de usuarios de Railway con «Unauthorized» al usar tokens de espacio de trabajo en CI, y la documentación de la CLI es contradictoria según la versión. No se puede comprobar sin ejecutar el pipeline con el token real. Si falla, las alternativas son conectar el repositorio al servicio desde Railway o el plan Hobby.

## Fuera de alcance

Cambios en la API, la base de datos y el despliegue del front.
