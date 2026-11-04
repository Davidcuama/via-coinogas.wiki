# Sprint 3 — Producto final

Resultados del Sprint 3 y cierre del proyecto VIA Compras para Coinogas. Las cifras se pueden verificar filtrando por el milestone «Sprint 3 - Producto final».

---

## 1. El punto de partida

El Sprint 2 cerró el circuito completo de gestión: radicar, recibir, filtrar, cambiar de estado, devolver con observaciones y corregir. El producto ya hacía lo esencial.

Quedaba pendiente ponerlo a disposición del cliente: un sistema que solo corre en un entorno de desarrollo no reemplaza al proceso actual. Además quedaban cuatro historias del backlog sin entregar, todas de prioridad media o baja.

---

## 2. Objetivo del Sprint 3

> Concluir y pulir el producto: entregar los indicadores que faltaban, desplegar la aplicación en una nube pública para ponerla a disposición del cliente, validar la interfaz con usuarios reales y dejar la documentación que permita operarla y mantenerla sin el equipo que la construyó.

El sprint concentra su peso en el cierre del producto más que en nuevo desarrollo.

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

### Consulta y trazabilidad

- **HU-26 · Exportación a Excel.** Desde la bandeja, el analista descarga en `.xlsx` exactamente lo que tiene filtrado en pantalla. Alimenta los reportes del área sin transcribir nada.
- **HU-28 · Bitácora de cambios.** El administrador ve en una sola pantalla todos los cambios de estado del sistema, con quién los hizo, cuándo y su observación, filtrables por consecutivo, usuario, estado y fechas.

### El tablero se actualiza solo

- **HU-33 · Actualización programada.** Todos los días a las 6:00 a. m. el servidor regenera los datos que lee Power BI. Si una corrida falla, se conservan completos los del día anterior y la página de indicadores lo avisa. El analista descarga los datos desde la aplicación y en Power BI solo pulsa *Actualizar*. Como el cliente no tiene licencias del servicio de Power BI, esta era la forma de que el tablero no dependiera de que alguien corriera un comando.

### La aplicación, en la nube

- **Desplegada en AWS EC2** con HTTPS: **[https://100-59-66-253.sslip.io](https://100-59-66-253.sslip.io)**. Respaldo diario automático de la base, actualización con vuelta atrás si algo falla y las cuentas del cliente ya creadas. El proceso y sus decisiones están en [[Despliegue-en-AWS]].

### Calidad al cierre

| | |
|---|---|
| Pruebas automatizadas | **424** |
| Pull requests fusionados | **41** |
| Migraciones versionadas | 14 |
| Protección de `main` | Activa, aplica también a administradores |

### Acumulado del proyecto

| | |
|---|---:|
| Historias entregadas | **36 de 37** |
| Story points entregados | **121 de 124 (98%)** |

---

## 5. Los entregables de cierre

- **Despliegue en nube pública** — **[https://100-59-66-253.sslip.io](https://100-59-66-253.sslip.io)**, en AWS EC2 con HTTPS. El enlace está también en el README del repositorio, y el proceso documentado en [[Despliegue-en-AWS]].
- **Casos de prueba del sprint** — ver [[Casos-de-Prueba-Sprint-3]].
- **Resultados de pruebas de usabilidad** — ejecución del protocolo diseñado en el Sprint 2 con usuarios finales. Ver [[Resultados-de-Pruebas-de-Usabilidad]].
- **Manual de usuario** — guía por tipo de usuario, con capturas. Ver [[Manual-de-Usuario]].
- **Caso de negocio final** — finanzas, riesgos, matriz RACI y viabilidad. Ver [[Caso-de-Negocio-Finanzas-Riesgos-y-Viabilidad]].
- **Informe de cierre** — funcionalidades, evidencias de calidad, riesgo residual y recomendaciones. Ver [[Informe-de-Cierre]].

---

## 6. Lo que no se entregó

Las cinco historias comprometidas en el sprint se entregaron. Del backlog del producto queda **una sola historia**, que no estaba comprometida en este sprint y **no es condición para operar el sistema**:

| Historia | Puntos | Prioridad |
|---|---:|---|
| HU-27 · Parametrización de áreas y prioridades | 3 | Media |

Hoy las áreas, los centros de costo y las prioridades se mantienen desde el panel de administración. La historia queda en el backlog con su estimación y su épica, lista para un eventual Sprint 4.

---

## 7. Dónde queda el proyecto

**El sistema reemplaza el Excel y el correo para el ciclo completo de un requerimiento de compra**, desde que el solicitante lo diligencia hasta que el área de compras lo cierra o lo devuelve. Eso era el objetivo del producto y está cumplido.

Quedan **dos condiciones para un uso productivo**:

1. **Completar la política de respaldo de la base de datos.** El servidor ya respalda la base todos los días; falta copiar esos respaldos fuera del servidor y probar una restauración completa. Es el riesgo de mayor impacto: cuando la operación abandone el Excel, este sistema pasa a ser el único registro del histórico de compras.
2. **Obtener las cifras de la operación actual** para medir la mejora contra una línea base real. Los indicadores del sistema ya producen el dato hacia adelante, pero falta el punto de partida.

Ninguna de las dos impide operar, y ambas están documentadas con responsable sugerido en el [[Informe-de-Cierre]].

---

_[[Pitch-Sprint-1]] · [[Pitch-Sprint-2]] · [[Informe-de-Cierre]] · [[Despliegue-en-AWS]] · [[Casos-de-Prueba-Sprint-3]]_
