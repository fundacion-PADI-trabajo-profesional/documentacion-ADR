---
title: "ADR-0023: Cierre de una evaluación sin completar"
nav_order: 23
---

# ADR-0023: Cierre de una evaluación sin completar

## Contexto

El equipo PADI pidió (1/12/2026) una opción "se rehusó a completar la evaluación". Hay chicos a los
que no se les puede terminar la evaluación: no quieren participar aunque se los llame más de una vez,
o casi no asistieron al jardín y la docente no puede evaluar un área.

En el instrumento, lo que el chico no hace se puntúa como incorrecto. En el sistema, en cambio, un
área sólo cierra (aprobada o desaprobada) cuando todas sus pautas están respondidas, y la evaluación
sólo cierra cuando cierran todas sus áreas. Esas evaluaciones quedaban "En progreso" para siempre y,
como las estadísticas y los reportes sólo cuentan áreas y evaluaciones aprobadas o desaprobadas,
esos chicos no aparecían en ningún número.

## Decisión

**Una marca en la evaluación, no un estado nuevo.** Columna nullable
`evaluaciones_estudiante.motivo_incompleta`: `rehuso` (se rehusó a participar), `no_evaluable` (no se
pudo evaluar, por inasistencias) o `null` (evaluación normal). Los estados siguen siendo N/E/A/D.

**Al cerrar, lo que falta responder cuenta como no logrado.** Cada área sin terminar se cierra con lo
que tenga cargado: desaprobada, salvo que los puntos ya cargados alcancen para aprobar. La evaluación
se recalcula de sus áreas con la regla de siempre (casi siempre desaprobada). No se crean respuestas:
las pautas sin responder siguen sin responder, y las áreas ya terminadas no se tocan.

**Qué áreas se cerraron sin completar no se guarda: se deduce** (evaluación con motivo + área
desaprobada + pautas sin responder). En la ficha y en el historial esas áreas dicen "Sin completar"
en vez de "Desaprobada", y la evaluación "Desaprobada · se rehusó" / "Desaprobada · no evaluada".

**Se puede deshacer.** `motivo: null` reabre: cada área vuelve al estado que dicen sus respuestas (sin
respuestas, "no iniciada") y se borra el motivo. Guardar respuestas en una evaluación cerrada sin
completar la reabre sola, recalculando todas las áreas.

**Endpoint propio:** `PUT /evaluaciones/:id/cierre-sin-completar` con `{ motivo }`. Valida con
`MOTIVO_INCOMPLETA_INVALIDO` y rechaza con `EVALUACION_YA_COMPLETA` si no queda ningún área por
cerrar. Permisos iguales a los de `datos-evaluador` (ADR 0020). Reglas puras en
`backend/functions/src/utils/cierre-sin-completar.ts` y `frontend/src/utils/cierreSinCompletar.ts`.

## Alternativas consideradas

- **Un estado nuevo ("incompleta").** Dice exactamente lo que pasó, pero todas las consultas de
  estadísticas y reportes filtran `estado_id in (A, D)`: habría que tocar cada una, o estos chicos
  siguen fuera de los números, que es lo contrario de lo pedido.
- **Completar las pautas con "No" automáticamente.** Cierra el área sin tocar nada más, pero borra la
  diferencia entre "se rehusó" y "contestó mal", y en las pautas de puntaje invertido "No" es la
  respuesta correcta.
- **Forzar a desaprobada toda área sin terminar.** Fue la primera versión. Un chico que logra 7 de 10
  pautas (aprueba con 6) y se rehúsa a las últimas quedaba desaprobado contra la regla del
  instrumento, y el estado discrepaba del puntaje que usan el heatmap y el listado de riesgo.
- **Motivo por área.** Más preciso, pero el pedido es sobre la evaluación y un solo motivo alcanza.

## Consecuencias

- La migración es aditiva (`backend/scripts/sql/2026-12-01-cierre-sin-completar.sql`) y **debe
  correrse antes de desplegar el backend**: el detalle y los listados traen todas las columnas.
- El test de contrato del backend lee el frontend: el frontend se mergea primero.
- Estas evaluaciones entran en estadísticas y reportes como cualquier otra, con su estado y su
  puntaje parcial. Un chico que casi no asistió baja los porcentajes de su escuela: es lo que pidió
  la Fundación, y el motivo queda guardado para poder separarlos después.
- Una evaluación puede quedar "Aprobada" con motivo si todas las áreas alcanzan con lo cargado.
- El motivo no sale en el Excel, el PDF ni el reporte de escuela; ahí se ve como una evaluación común.
- Si al reabrir por carga de respuestas la evaluación vuelve a quedar incompleta, hay que cerrarla
  de nuevo a mano.
