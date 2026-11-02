# Sprint 2 — Gestión, evidencias y consulta

Resultados del Sprint 2 del proyecto VIA Compras para Coinogas. Las cifras se pueden verificar filtrando por el milestone «Sprint 2 - Gestion, evidencias y consulta».

---

## 1. El punto de partida

El Sprint 1 entregó el flujo de radicación de punta a punta y la mitad de la capa analítica. Quedaron dos frentes abiertos:

- El cliente pidió tres cosas puntuales que no estaban en el alcance original: adjuntar archivos (no solo fotografías), un aviso de confirmación antes de enviar el requerimiento, y un correo de confirmación para el propio solicitante.
- Dos historias de la capa analítica (HU-29, HU-30) quedaron condicionadas a confirmar con el cliente si Coinogas cuenta con licencias de Power BI.

---

## 2. Objetivo del Sprint 2

> Entregar lo que pidió el cliente -adjuntar archivos, aviso antes de enviar y correo de confirmación al solicitante-, cerrar la capa analítica pendiente del Sprint 1 (HU-29 y HU-30), y avanzar la bandeja de gestión del área de compras: filtros, ficha completa del requerimiento, cambio de estados, devolución con observaciones y proveedores sugeridos.

---

## 3. Alcance comprometido

| | Historias | Story points |
|---|---:|---:|
| Comprometido | 13 | 47 |

Prioridad del cliente: HU-11 (adjuntar archivos), HU-34 (aviso antes de enviar) y HU-35 (correo al solicitante) se trabajan primero.

---

## 4. Resultados del sprint

| | Historias | Story points |
|---|---:|---:|
| Comprometido | 13 | 47 |
| **Entregado** | **17** | **62** |
| Movido al backlog posterior | 3 | 11 |

Se entregaron **62 puntos sobre un compromiso de 47**. Tres de las 17 historias cerradas (HU-08, HU-09 y HU-19) se habían adelantado durante el Sprint 1, de modo que el trabajo propio del sprint fueron 14 historias.

### Lo que el cliente pidió, entregado

- **HU-11 · Adjuntar fotografías y archivos.** La historia se reescribió durante el sprint para admitir documentos de soporte y no solo fotos, que era lo que el cliente necesitaba.
- **HU-34 · Aviso antes de enviar.** Un paso de confirmación antes de radicar, para que nadie envíe por error.
- **HU-35 · Correo de confirmación al solicitante.** Antes el solicitante enviaba y se quedaba sin saber si había llegado; ahora recibe su consecutivo por correo.

### El circuito de gestión del área de compras

- **HU-20 y HU-21 · Bandeja con filtros.** Una sola pantalla con todo lo radicado, filtrable por estado, área, prioridad y rango de fechas, y ordenable para decidir qué atender primero.
- **HU-22 · Ficha completa.** El detalle íntegro de cada requerimiento, con sus ítems, especificaciones y adjuntos.
- **HU-23 · Gestión de estados.** Cada requerimiento avanza por estados con su bitácora, y las transiciones se validan contra el estado que hay en la base de datos.
- **HU-24 · Devolución con observaciones.** Compras devuelve indicando qué falta; el solicitante lo ve destacado en su pantalla, lo corrige y lo reenvía. Con esta historia el circuito de gestión queda cerrado: un formato incompleto deja de quedarse detenido en un correo sin respuesta.
- **HU-25 · Histórico del solicitante.** Cada quien consulta y busca lo que radicó, con el estado de cada solicitud, sin llamar a compras.

### La capa analítica, que venía pendiente del Sprint 1

- **HU-29 · Vistas de solo lectura** sobre las que se consulta sin tocar las tablas transaccionales, con un rol de base de datos restringido.
- **HU-30 · Tablero de indicadores** con volumen por mes, distribución por área y por prioridad, y filtros de fecha y área.

### Calidad

**384 pruebas automatizadas** corriendo sobre PostgreSQL en cada integración, con Ruff y `pip-audit` en el mismo pipeline. La rama `main` quedó protegida: sin commits directos, con revisión de un compañero y los tres checks en verde como condición para fusionar.

---

## 5. Lo que no se entregó

| Historia | Puntos | Por qué |
|---|---:|---|
| HU-27 · Parametrización de áreas y prioridades | 3 | No estaba asignada en el reparto del sprint |
| HU-31 · Indicador de tiempo de atención | 5 | Sin asignar; dependía de la capa analítica recién terminada |
| HU-32 · Indicador de tasa de devolución | 3 | Sin asignar; depende de los estados de HU-23 |

Las tres se movieron al backlog en lugar de forzarlas al cierre del sprint. HU-31 y HU-32 se retomaron en el Sprint 3.

**Decisión registrada con el cliente:** Coinogas confirmó que **no cuenta con licencias de Power BI**. No bloqueó la entrega — el tablero se construyó con Power BI Desktop, que es gratuito, y el archivo quedó versionado en el repositorio. Lo único que se pierde es abrirlo desde un navegador. Ver [[Acuerdos-con-el-Cliente]] y [[Tablero-de-Indicadores]].

---

## 6. Próximos pasos

El Sprint 3 cierra el producto: exportación del consolidado a Excel, bitácora de cambios, los dos indicadores que quedaron pendientes y la actualización programada del tablero.

Fuera del código, el Sprint 3 concentra los entregables de cierre: **despliegue en una nube pública**, **ejecución de las pruebas de usabilidad** con usuarios reales sobre el protocolo diseñado en este sprint, el **manual de usuario** para el cliente y la **versión final del caso de negocio**.

[[Casos-de-Prueba-Sprint-2]] · [[Pitch-Sprint-1]]