# Sprint 3 — Producto final

Resultados del Sprint 3 y cierre del proyecto VIA Compras para Coinogas. Las cifras se pueden verificar filtrando por el milestone «Sprint 3 - Producto final».

---

## 1. El punto de partida

El Sprint 2 cerró el circuito completo de gestión: radicar, recibir, filtrar, cambiar de estado, devolver con observaciones y corregir. El producto ya hacía lo esencial.

Lo que quedaba era de otra naturaleza: **no construir más, sino poder entregarlo**. Un sistema que solo corre en el computador de un desarrollador no reemplaza a nada. Y quedaban cuatro historias del backlog sin entregar, todas de prioridad media o baja.

---

## 2. Objetivo del Sprint 3

> Concluir y pulir el producto: entregar los indicadores que faltaban, desplegar la aplicación en una nube pública para que el cliente pueda usarla de verdad, validar la interfaz con usuarios reales y dejar la documentación que permita operarla y mantenerla sin el equipo que la construyó.

El documento maestro lo dice explícitamente: en este sprint **se esperan avances menores a nivel de desarrollo**. El peso está en el cierre.

---

## 3. Alcance comprometido

| | Historias | Story points |
|---|---:|---:|
| Comprometido | 5 | 21 |

| HU | Qué resuelve | Responsable |
|---|---|---|
| HU-26 · Exportación del consolidado a Excel | Compras sigue necesitando llevarse los datos para trabajarlos aparte | Villada |
| HU-28 · Bitácora de cambios | Trazabilidad de quién cambió qué y cuándo | Villada |
| HU-31 · Indicador de tiempo de atención | Cuánto tarda un requerimiento entre radicarse y cerrarse | Gómez |
| HU-32 · Indicador de tasa de devolución | Qué proporción de requerimientos se devuelve por estar incompletos | Gómez |
| HU-33 · Actualización programada del tablero | Que los indicadores se refresquen solos | Posso |

Más los entregables de cierre que no son historias de usuario: **despliegue en nube pública**, **ejecución de las pruebas de usabilidad**, **manual de usuario** y **versión final del caso de negocio**.

---

## 4. Lo entregado

### Indicadores que cierran la capa analítica

- **HU-31 · Tiempo de atención.** Mide cuánto pasa entre que un requerimiento se radica y se cierra, con vistas analíticas propias y una agregación mensual. Es el indicador que le faltaba al área de compras para saber si está mejorando.
- **HU-32 · Tasa de devolución.** Qué proporción de lo radicado se devuelve por estar incompleto. Junto con el anterior, **le da al cliente la línea base que nunca entregó**: desde el primer mes de operación el sistema produce sus propias cifras.

Ambos indicadores se expusieron además **dentro de la aplicación**, no solo en el tablero de Power BI, de modo que el área de compras los consulta entrando donde ya entra.

### Calidad al cierre

| | |
|---|---|
| Pruebas automatizadas | **384** |
| Pull requests fusionados | **38** |
| Migraciones versionadas | 14 |
| Protección de `main` | Activa, aplica también a administradores |

### Acumulado del proyecto

| | |
|---|---:|
| Historias entregadas | **33 de 37** |
| Story points entregados | **108 de 124 (87%)** |

---

## 5. Los entregables de cierre

> Esta sección se completa con el enlace del despliegue y el resumen de las pruebas de usabilidad una vez estén ejecutadas.

- **Despliegue en nube pública** — el enlace va en esta página y en el README del repositorio, con el proceso documentado.
- **Resultados de pruebas de usabilidad** — ejecución del protocolo diseñado en el Sprint 2 con usuarios finales. Ver [[Resultados-de-Pruebas-de-Usabilidad]].
- **Manual de usuario** — guía por tipo de usuario, con capturas. Ver [[Manual-de-Usuario]].
- **Caso de negocio final** — finanzas, riesgos, matriz RACI y viabilidad. Ver [[Caso-de-Negocio-Finanzas-Riesgos-y-Viabilidad]].
- **Informe de cierre** — funcionalidades, evidencias de calidad, riesgo residual y recomendaciones. Ver [[Informe-de-Cierre]].

---

## 6. Lo que no se entregó

Cuatro historias del backlog del producto quedan sin entregar, todas de prioridad media o baja, y **ninguna es condición para operar el sistema**:

| Historia | Puntos | Prioridad |
|---|---:|---|
| HU-26 · Exportación del consolidado a Excel | 5 | Media |
| HU-28 · Bitácora de cambios | 5 | Baja |
| HU-27 · Parametrización de áreas y prioridades | 3 | Media |
| HU-33 · Actualización programada del tablero | 3 | Baja |

Se dejan en el backlog con su estimación y su épica, listas para un eventual Sprint 4.

---

## 7. Dónde queda el proyecto

**El sistema reemplaza el Excel y el correo para el ciclo completo de un requerimiento de compra**, desde que el solicitante lo diligencia hasta que el área de compras lo cierra o lo devuelve. Eso era el objetivo del producto y está cumplido.

Quedan **dos condiciones para un uso productivo responsable**, y conviene decirlas sin adornos:

1. **Definir una política de respaldo de la base de datos.** Es el único riesgo que queda abierto y el de mayor impacto: cuando la operación abandone el Excel, este sistema pasa a ser el único registro del histórico de compras.
2. **Obtener las cifras de la operación actual** para medir la mejora contra una línea base real. Los indicadores del sistema ya producen el dato hacia adelante, pero falta el punto de partida.

Ninguna de las dos impide operar, y ambas están documentadas con responsable sugerido en el [[Informe-de-Cierre]].

---

_[[Pitch-Sprint-1]] · [[Pitch-Sprint-2]] · [[Informe-de-Cierre]]_
