# Casos de Prueba — Sprint 2

Casos de prueba de las historias desarrolladas en el Sprint 2, en formato
Dado/Cuando/Entonces, con la prueba automática que cubre cada uno.

## Tabla de trazabilidad

| CP | HU | Tipo | Prueba automática |
|---|---|---|---|
| CP-S2-01 | HU-34 | Escenario (plantilla) | `AvisoConfirmacionRadicacionTests` (5) |
| CP-S2-02 | HU-29 | Integración (vistas SQL) | `VistasAnaliticasTests` (5) |
| CP-S2-03 | HU-22 | Integración (vista + permisos) | `FichaRequerimientoTests` (7) |

---

## CP-S2-01 · Aviso de confirmación antes de enviar — HU-34

**Dado** un solicitante con el formulario de radicación diligenciado y válido,
**Cuando** pulsa «Radicar requerimiento»,
**Entonces** no se envía de inmediato: aparece un aviso que resume solicitante,
prioridad, fecha requerida y número de ítems, y solo al pulsar «Confirmar y
radicar» se crea el requerimiento. Si pulsa «Revisar de nuevo», vuelve al
formulario sin radicar.

**Flujo alternativo:** si faltan campos obligatorios, la validación de HU-15
frena antes del aviso. «Guardar borrador» no pasa por el aviso.

**Criterios de aceptación**
- El formulario incluye el modal de confirmación con su resumen.
- Una radicación confirmada (POST válido) crea el requerimiento.
- Un envío inválido no crea nada.
- Guardar borrador omite el aviso.

**Cubierto por:** `AvisoConfirmacionRadicacionTests` (5 pruebas).

---

## CP-S2-02 · Vistas analíticas de solo lectura — HU-29

**Dado** requerimientos con sus ítems radicados,
**Cuando** se consultan las vistas `analitica_requerimientos` y `analitica_items`,
**Entonces** devuelven los datos desnormalizados (área, centro de costo,
prioridad, fechas, año/mes, conteo de ítems y total estimado) listos para el
tablero, sin exponer las tablas transaccionales.

**Flujo alternativo:** un requerimiento sin ítems reporta 0 ítems y total 0.
Intentar escribir a través de la vista está prohibido.

**Criterios de aceptación**
- La vista de requerimientos trae área, prioridad, fechas y total.
- El rol de BD de solo lectura no puede insertar/actualizar/eliminar.
- Power BI Desktop se conecta y carga sin transformaciones manuales.
- El diccionario de campos está documentado en la Wiki.

**Cubierto por:** `VistasAnaliticasTests` (5 pruebas).

---

## CP-S2-03 · Ficha completa del requerimiento — HU-22

**Dado** un analista de compras autenticado,
**Cuando** abre la ficha de un requerimiento desde la bandeja,
**Entonces** ve el encabezado completo, quién lo radicó, la justificación, los
ítems con sus especificaciones y marcas, los precios y el total estimado.

**Flujo alternativo:** un solicitante que intenta abrir la ficha recibe 403;
un consecutivo inexistente devuelve 404; sin sesión se redirige al ingreso.

**Criterios de aceptación**
- El analista y el administrador ven la ficha completa.
- Se muestran ítems, especificaciones, marcas y total.
- Un solicitante no accede a la ficha de gestión (403).
- Consecutivo inexistente → 404.
- Las fotografías adjuntas: pendiente de integrar con HU-11 (bloque ya preparado).

**Cubierto por:** `FichaRequerimientoTests` (7 pruebas).
