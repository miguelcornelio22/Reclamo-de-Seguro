# Documentación del caso — Reclamo de Seguro

## Problema

Una aseguradora necesita automatizar la evaluación de reclamos: validar que
la póliza exista y esté vigente, calcular el monto a reconocer según el tipo
de cobertura, y decidir si el reclamo se aprueba de forma automática, pasa a
revisión humana (montos altos) o se rechaza por incumplimiento (sin póliza,
sin cobertura o póliza vencida).

## Por qué LangGraph

El proceso tiene puntos de fricción típicos de un flujo real:
- Depende de una fuente externa (el archivo/API de pólizas), que puede
  fallar o demorar.
- Algunos reclamos requieren que un humano intervenga antes de continuar.
- Es necesario poder auditar cómo llegó el sistema a una decisión.

LangGraph resuelve estos tres puntos con **estado explícito**,
**checkpoints** por nodo y la posibilidad de **retomar o bifurcar** la
ejecución desde cualquier punto guardado, en lugar de tener que rehacer todo
el flujo desde cero.

## Decisiones de diseño

- **Loop controlado en `tomar_decision`**: en vez de pausar la ejecución con
  un `interrupt`, el diseño usa un contador (`intentos`) para simular la
  espera de una decisión humana y evitar loops infinitos si nunca llega
  dicha decisión (a partir de 2 intentos, el caso pasa a `Revisión`).
- **Errores como parte del estado, no excepciones**: `validar_poliza` y
  `validar_cobertura` devuelven un campo `errores` en lugar de lanzar
  excepciones, de modo que el flujo completo (incluyendo `eventos`) queda
  documentado dentro del propio estado, incluso en el camino de error.
- **`eventos` como acumulador (`Annotated[list[str], add]`)**: cada nodo
  agrega sus propios eventos sin necesidad de leer y reescribir la lista
  completa, lo que evita condiciones de carrera al mezclar ramas
  (checkpoints, forks) sobre el mismo estado.
- **Fuente de pólizas externa (CSV)**: se separó explícitamente de la lógica
  del grafo (`data/polizas.csv`) para representar la dependencia de un
  sistema externo (equivalente a una API de cobertura), que es justamente el
  punto donde se recomienda ubicar el checkpoint de replay.

## Checkpoints usados

| Checkpoint (antes de...) | Uso demostrado |
|---|---|
| `validar_cobertura` | Replay: reanudar sin repetir `recibir_reclamo` / `validar_poliza` |
| `tomar_decision` | Fork con `decision_humana` = Aprobado / Rechazado |
| `validar_poliza` | Fork por corrección de dato (número de póliza) |

## Capacidad clave de la opción (replay)

El Caso 2 de la demo simula el escenario pedido por la consigna: se guarda
un checkpoint antes de la validación de cobertura (el paso que en un
escenario real llamaría a una API externa) y se reanuda la ejecución desde
ese checkpoint. Los nodos previos no se vuelven a ejecutar — el `evento` de
`recibir_reclamo` y `validar_poliza` aparece una sola vez en el estado
final, evidenciando que el flujo continuó y no se reinició desde cero.

## Capacidades adicionales demostradas

Sobre la base pedida, la implementación entregada añade:
- **Fork por decisión humana** (Caso 3): usa `update_state` para inyectar
  `decision_humana` sobre un checkpoint anterior a `tomar_decision`.
- **Fork por corrección de dato** (Caso 6): corrige la póliza de un cliente
  y continúa desde `validar_poliza`, mostrando la ruta original y la nueva
  rama.
- **Manejo de errores de datos externos** (Casos 4 y 5): cliente sin póliza
  registrada y póliza vencida, ambos documentados en `eventos` y reflejados
  en `decision`.

## Aprendizaje

LangGraph permite modelar este proceso como un grafo con estado persistente
en lugar de una secuencia de funciones, lo que aporta trazabilidad completa
(`eventos`), recuperación ante fallas de fuentes externas (replay) y
capacidad de corrección de datos o intervención humana sin perder el
contexto ya procesado (fork), algo difícil de lograr con un script lineal
tradicional.
