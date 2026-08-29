# Proyecto M3 — Opción B: Reclamo de Seguro (LangGraph)

Persistencia, checkpointing y replay aplicados a un flujo de evaluación de
reclamos de seguro, implementado con **LangGraph**.

## 1. Descripción del caso de negocio

Un cliente presenta un reclamo de seguro. El sistema valida la póliza contra
un archivo externo (`data/polizas.csv`), verifica que la cobertura esté
vigente, estima el monto a pagar según el tipo de cobertura, y decide si el
reclamo se **aprueba automáticamente**, requiere **aprobación humana**, o se
**rechaza/revisa** por error (póliza inexistente, sin cobertura o vencida).

La capacidad clave exigida por la consigna (**replay ante falla de una
fuente externa**) se demuestra guardando un checkpoint justo antes de
`validar_cobertura` y reanudando la ejecución desde ese punto sin repetir
los nodos anteriores. Además, el proyecto incorpora dos capacidades
adicionales sobre la base pedida: **fork** por corrección de un dato
(póliza) y un **loop controlado de aprobación humana** con límite de
reintentos.

## 2. Diagrama del flujo

```mermaid
graph TD;
	__start__([__start__]):::first
	recibir_reclamo(recibir_reclamo)
	validar_poliza(validar_poliza)
	validar_cobertura(validar_cobertura)
	estimar_monto(estimar_monto)
	tomar_decision(tomar_decision)
	solicitar_aprobacion(solicitar_aprobacion)
	generar_respuesta(generar_respuesta)
	__end__([__end__]):::last
	__start__ --> recibir_reclamo;
	recibir_reclamo --> validar_poliza;
	validar_poliza --> validar_cobertura;
	validar_cobertura --> estimar_monto;
	estimar_monto --> tomar_decision;
	tomar_decision -. respuesta .-> generar_respuesta;
	tomar_decision -. solicitar .-> solicitar_aprobacion;
	solicitar_aprobacion --> tomar_decision;
	generar_respuesta --> __end__;
	classDef default fill:#f2f0ff,line-height:1.2
	classDef first fill-opacity:0
	classDef last fill:#bfb6fc
```

## 3. Estado (`ReclamoState`)

Definido en `src/state.py` con `TypedDict`:

| Campo | Descripción |
|---|---|
| `reclamo_id`, `cliente`, `poliza`, `descripcion` | Datos de entrada del reclamo |
| `tipo_reclamo` | Tipo declarado por el cliente |
| `tipo_poliza`, `cobertura`, `vencimiento` | Provienen de la validación contra `polizas.csv` |
| `monto_estimado` | Monto calculado en `estimar_monto` |
| `decision` | `Aprobado` / `Rechazado` / `Pendiente` / `Revisión` / `Sin póliza` / `Sin cobertura` |
| `requiere_aprobacion` | Indica si el caso está esperando decisión humana |
| `decision_humana` | Valor inyectado vía `update_state` para simular aprobación/rechazo humano |
| `errores` | Lista de errores de validación |
| `eventos` | Acumulador (`Annotated[list[str], add]`) con la trazabilidad completa del reclamo |
| `intentos` | Contador usado por el loop de aprobación humana |

## 4. Nodos y responsabilidad

| Nodo | Responsabilidad |
|---|---|
| `recibir_reclamo` | Registra el ingreso del reclamo |
| `validar_poliza` | Busca cliente + póliza en `polizas.csv`; marca error si no existe |
| `validar_cobertura` | Verifica cobertura y vigencia de la póliza |
| `estimar_monto` | Calcula el monto a pagar (90% si cobertura total, 40% si parcial) |
| `tomar_decision` | Decide el resultado; controla el loop de aprobación humana (máx. 2 intentos) |
| `solicitar_aprobacion` | Punto de espera / checkpoint para decisión humana |
| `generar_respuesta` | Arma la respuesta final para el cliente |

## 5. Checkpoints y `thread_id`

- El grafo se compila con `InMemorySaver` (`src/graph.py`), suficiente para la
  demo local. Puede reemplazarse por `SqliteSaver`/`PostgresSaver` para
  persistencia real.
- Cada ejecución usa un `thread_id` identificable (p. ej. `thread-caso2`),
  lo que permite recuperar el historial completo de esa conversación con
  `get_state_history`.
- **Checkpoint recomendado por la consigna:** antes de `validar_cobertura`
  (simula el punto justo previo a la llamada a la fuente/API externa).

## 6. Cómo reproducir replay, fork y aprobación humana

- **Replay** (Caso 2): se busca en el historial el snapshot cuyo `next` es
  `("validar_cobertura",)` y se reinvoca el grafo con `graph.invoke(None, snapshot.config)`.
  Los nodos anteriores (`recibir_reclamo`, `validar_poliza`) no se vuelven a
  ejecutar; el flujo continúa desde el hito guardado.
- **Aprobación humana con fork** (Caso 3): se ubica el snapshot antes de
  `tomar_decision` y se aplica `graph.update_state(config, values={"decision_humana": "Aprobado"})`
  (o `"Rechazado"`) para crear una rama alternativa a partir de ese checkpoint.
- **Fork por corrección de dato** (Caso 6): se ubica el snapshot antes de
  `validar_poliza` y se corrige el número de póliza (y datos asociados) con
  `update_state`, generando una nueva rama que reprocesa el reclamo con el
  dato correcto sin repetir la recepción original.

## 7. Instalación

```bash
python -m venv .venv
source .venv/bin/activate   # En Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## 8. Ejecución

```bash
python -m demo.demo
```

Esto corre los 6 escenarios de la demo: aprobación automática, checkpoint +
replay, fork con aprobación/rechazo humano, cliente sin póliza, cliente sin
cobertura (póliza vencida) y fork por corrección de dato.

También puede explorarse de forma interactiva en `Trabajo_Final_M3.ipynb`
(incluido en la raíz del repo), que además grafica el grafo con
`draw_mermaid_png()`.

## 9. Datos de ejemplo

`data/polizas.csv` incluye pólizas de ejemplo para los 6 casos de la demo:
aprobación automática, aprobación humana, póliza inexistente, póliza vencida
y dos pólizas para el mismo cliente (usadas en el escenario de fork).

## 10. Resultado esperado de la demo

Para cada caso se imprime el estado final del reclamo (`decision`, `eventos`,
`monto_estimado`, etc.). En particular:

- Caso 1 y 2: `decision = "Aprobado"` automático (monto ≤ 3000).
- Caso 3A: `decision = "Aprobado"` tras `decision_humana = "Aprobado"`.
- Caso 3B: `decision = "Rechazado"` tras `decision_humana = "Rechazado"`.
- Caso 4: `decision = "Sin póliza"`.
- Caso 5: `decision = "Sin cobertura"` (póliza vencida).
- Caso 6: la rama original queda en `"Revisión"` (se agotan los intentos sin
  decisión humana) y la rama del fork con la póliza corregida llega a
  `"Aprobado"` automático.

## 11. Estructura del repositorio

```
reclamo-seguro-langgraph/
├── README.md
├── requirements.txt
├── data/
│   └── polizas.csv
├── src/
│   ├── state.py        # Definición del estado
│   ├── nodes.py         # Nodos del grafo
│   └── graph.py         # Construcción y compilación del grafo
├── demo/
│   └── demo.py           # Script con los 6 escenarios de demo
├── docs/
│   └── caso.md            # Documentación extendida del caso
└── Trabajo_Final_M3.ipynb   # Notebook original (exploración interactiva)
```
