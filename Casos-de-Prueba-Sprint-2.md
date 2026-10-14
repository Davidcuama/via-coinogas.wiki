# Casos de Prueba — Sprint 2

Casos de prueba de las historias desarrolladas en el Sprint 2, en formato
Dado/Cuando/Entonces, con la prueba automática que cubre cada uno.

## Tabla de trazabilidad

| CP | HU | Tipo | Prueba automática |
|---|---|---|---|
| CP-S2-01 | HU-34 | Escenario (plantilla) | `AvisoConfirmacionRadicacionTests` (5) |
| CP-S2-02 | HU-29 | Integración (vistas SQL) | `VistasAnaliticasTests` (5) |
| CP-S2-03 | HU-22 | Integración (vista + permisos) | `FichaRequerimientoTests` (7) |
| CP-S2-04 | HU-21 | Integración (vista + filtros GET) | `FiltrosBandejaTests` (16) |
| CP-S2-05 | HU-21 | Integración (ordenamiento) | `FiltrosBandejaTests` (16, mismas pruebas) |
| CP-S2-06 | HU-13 | Integración (formulario + transacción) | `ProveedoresSugeridosTests` (13) |
| CP-S2-07 | HU-14 | Unitaria (modelo) + integración (formulario) | `ProductosSustitutosTests` (9) |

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

---

## CP-S2-04 · Filtrar la bandeja de compras — HU-21

**Dado** un analista de compras autenticado con requerimientos radicados de
varias áreas, prioridades y fechas,
**Cuando** elige un área, una prioridad o un rango de fechas de radicación y
pulsa «Aplicar»,
**Entonces** la bandeja muestra solo los requerimientos que cumplen todos los
criterios elegidos, indica cuántos resultados hay y conserva los filtros al
cambiar de página.

**Flujo alternativo:** si ningún requerimiento coincide, se muestra un aviso
en lugar de la tabla vacía. Un valor inválido en la URL (un área que no existe,
una fecha mal escrita, un rango con «desde» posterior a «hasta») se informa y
ese criterio no se aplica, sin vaciar ni romper la bandeja. Un solicitante no
puede entrar a la bandeja (403).

**Criterios de aceptación**
- Filtra por área, por prioridad y por rango de fechas de radicación.
- Los filtros se combinan entre sí.
- Los filtros viajan en la URL: la vista filtrada se puede recargar, compartir y paginar.
- Un parámetro inválido no rompe la bandeja.
- «Limpiar» vuelve a la bandeja completa.
- El filtro por estado se agrega cuando HU-23 cree el campo `estado`.

**Cubierto por:** `FiltrosBandejaTests` — happy: `test_filtra_por_area`,
`test_filtra_por_prioridad`, `test_filtra_por_rango_de_fechas_de_radicacion`,
`test_los_filtros_se_combinan`, `test_la_paginacion_conserva_los_filtros`;
alterno: `test_sin_coincidencias_muestra_un_aviso_y_no_falla`,
`test_un_valor_invalido_se_informa_y_no_vacia_la_bandeja`,
`test_un_rango_invertido_se_rechaza_y_no_se_aplica`,
`test_un_solicitante_no_puede_filtrar_la_bandeja`.

---

## CP-S2-05 · Ordenar la bandeja de compras — HU-21

**Dado** un analista con la bandeja abierta,
**Cuando** elige «Ordenar por» prioridad, fecha requerida o fecha de radicación,
**Entonces** la bandeja se reordena: por prioridad (Alta primero, y a igual
prioridad la fecha requerida más próxima), por la fecha requerida más próxima,
o por fecha de radicación ascendente o descendente.

**Flujo alternativo:** sin orden elegido, o con un orden desconocido en la URL,
se usa el orden por defecto: de lo más reciente a lo más antiguo.

**Cubierto por:** `FiltrosBandejaTests` — happy: `test_ordena_por_prioridad_con_alta_primero`,
`test_ordena_por_la_fecha_requerida_mas_proxima`, `test_ordena_de_lo_mas_antiguo_a_lo_mas_reciente`;
alterno: `test_un_orden_desconocido_cae_en_el_orden_por_defecto`.

---

## CP-S2-06 · Sugerir hasta tres proveedores — HU-13

**Dado** un solicitante diligenciando el formulario de radicación,
**Cuando** escribe el nombre y el teléfono de uno, dos o tres proveedores y radica,
**Entonces** los proveedores quedan guardados con el requerimiento, en el
orden en que los escribió, y el área de compras los ve en la ficha (con el
teléfono como enlace para llamar) y en el correo de aviso.

**Flujo alternativo:** sugerir proveedores es opcional; radicar sin ninguno
funciona. Una fila con nombre y sin teléfono, o con teléfono y sin nombre, o
con un teléfono inválido (letras, menos de 7 o más de 15 dígitos), bloquea la
radicación, marca la fila y conserva todo lo diligenciado. No se aceptan más
de tres.

**Criterios de aceptación**
- El formulario ofrece tres filas: nombre o razón social, teléfono y observaciones.
- Texto libre: no hay maestro de proveedores (acuerdo n.º 3 con el cliente).
- Una fila empezada exige nombre y teléfono válido.
- Se guardan en la misma transacción que el requerimiento.
- Se muestran en la ficha de compras y en el correo de aviso.
- El borrador (HU-18) también los conserva.

**Cubierto por:** `ProveedoresSugeridosTests` — happy:
`test_radicar_guarda_los_proveedores_con_su_telefono`, `test_sugerir_proveedores_es_opcional`,
`test_la_ficha_de_compras_muestra_los_proveedores`, `test_el_correo_a_compras_incluye_los_proveedores`,
`test_el_borrador_conserva_los_proveedores`; alterno:
`test_un_proveedor_sin_telefono_bloquea_la_radicacion`,
`test_un_telefono_sin_nombre_bloquea_la_radicacion`,
`test_un_telefono_con_letras_o_muy_corto_es_invalido`,
`test_no_se_aceptan_mas_de_tres_proveedores`.

---

## CP-S2-07 · Indicar productos o servicios sustitutos — HU-14

**Dado** un solicitante diligenciando el formulario de radicación,
**Cuando** marca que sí existen productos o servicios sustitutos, escribe
cuáles y radica,
**Entonces** el requerimiento queda con la respuesta y la descripción, y el
área de compras las ve en la ficha y en el correo de aviso.

**Flujo alternativo:** por defecto la respuesta es «no». Si marca «sí» y deja
la descripción vacía (o solo con espacios), la radicación se bloquea con un
mensaje que pide escribir cuáles. Si responde «no», lo que haya escrito en la
descripción se descarta.

**Criterios de aceptación**
- Pregunta de sí o no; la descripción aparece solo si responde que sí.
- «Sí» sin descripción no se puede radicar (lo valida el servidor y el modelo).
- Se muestra en la ficha de compras y en el correo de aviso.
- El borrador (HU-18) conserva la respuesta.

**Cubierto por:** `ProductosSustitutosTests` — happy: `test_radicar_con_sustitutos_guarda_cuales`,
`test_la_ficha_y_el_correo_muestran_los_sustitutos`, `test_el_borrador_conserva_la_respuesta`;
alterno: `test_marcar_que_hay_sustitutos_sin_decir_cuales_bloquea_la_radicacion`,
`test_si_responde_que_no_se_descarta_lo_escrito`, `test_el_modelo_tambien_exige_la_descripcion`.