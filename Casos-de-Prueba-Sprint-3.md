# Casos de Prueba — Sprint 3

Casos de prueba de las historias desarrolladas en el Sprint 3 y del despliegue, en formato Dado/Cuando/Entonces, con la prueba automática que cubre cada uno.

## Tabla de trazabilidad

| CP | HU | Tipo | Prueba automática |
|---|---|---|---|
| CP-S3-01 | HU-26 | Integración (vista + filtros + archivo) | `ExportarExcelTests` (6) |
| CP-S3-02 | HU-28 | Integración (vista + permisos) + unitaria (formulario de filtros) | `BitacoraCambiosVistaTests` (8), `FiltroBitacoraFormTests` (3) |
| CP-S3-03 | HU-31 | Integración (vistas SQL) + servicio + pantalla | `TiempoAtencionAnaliticaTests` (4), `IndicadoresServicioTests` (2), `IndicadoresVistaWebTests` (4) |
| CP-S3-04 | HU-32 | Integración (vistas SQL) + servicio | `TasaDevolucionAnaliticaTests` (3), `IndicadoresDevolucionServicioTests` (2) |
| CP-S3-05 | HU-33 | Unitaria (servicio) + comando + pantalla y descarga | `ActualizacionTableroTests` (10), `ComandoActualizarTableroTests` (3), `EstadoTableroVistaWebTests` (6) |
| CP-S3-06 | Despliegue | Configuración de producción | `ConfiguracionProduccionTests` (4) |
| CP-S3-07 | Despliegue | Manual, sobre el servidor de producción | — |

**Totales al cierre del sprint:** 424 pruebas automáticas, todas en verde en el CI sobre PostgreSQL; cobertura de código del 95 %.

---

## CP-S3-01 · Exportar la bandeja a Excel — HU-26

**Dado** un analista de compras en la bandeja, con o sin filtros aplicados,
**Cuando** pulsa «Exportar a Excel»,
**Entonces** descarga un archivo `.xlsx` con una fila por requerimiento: consecutivo, estado, fechas, solicitante, área, centro de costo, prioridad, número de ítems, total estimado y justificación.

**Flujo alternativo:** si la bandeja está filtrada, por ejemplo por área y estado, el archivo trae solo eso y no todo el sistema. Sin requerimientos, el archivo sale con los encabezados y sin filas. Un solicitante que intenta exportar recibe 403.

**Criterios de aceptación**
- El archivo es un `.xlsx` válido, que se descarga con su nombre y fecha.
- Respeta los mismos filtros que tiene la bandeja en pantalla.
- Marca cuándo el total es parcial porque algún ítem no tiene precio.
- Solo Analista y Administrador pueden exportar.

**Cubierto por:** `ExportarExcelTests` (6 pruebas): `test_el_archivo_es_un_xlsx_descargable`, `test_trae_una_fila_por_requerimiento_con_el_consecutivo_y_el_total`, `test_respeta_los_filtros_de_la_bandeja`, `test_sin_requerimientos_el_archivo_solo_trae_encabezados`, `test_generar_excel_requerimientos_marca_el_total_parcial`, `test_solo_analista_o_administrador_pueden_exportar`.

---

## CP-S3-02 · Bitácora de cambios — HU-28

**Dado** un administrador del sistema,
**Cuando** abre «Bitácora» en la barra superior,
**Entonces** ve, en una sola lista, todos los cambios de estado de todos los requerimientos, del más reciente al más antiguo, con quién hizo cada cambio, cuándo y su observación.

**Flujo alternativo:** puede filtrar por consecutivo, por quien hizo el cambio, por el nuevo estado y por rango de fechas. Si la fecha «desde» es posterior a «hasta», ese filtro se descarta en lugar de devolver una lista vacía sin explicación. Sin cambios registrados, la página sale vacía pero no falla. Un analista o un solicitante no ven el enlace, y si entran por la dirección directa reciben 403.

**Criterios de aceptación**
- Se ve quién hizo el cambio, qué cambió, cuándo y la observación.
- Los filtros se combinan entre sí.
- Es exclusiva del perfil Administrador. El analista sigue viendo la historia de cada requerimiento en su ficha.

**Cubierto por:** `BitacoraCambiosVistaTests` (8 pruebas) y `FiltroBitacoraFormTests` (3 pruebas).

---

## CP-S3-03 · Indicador de tiempo de atención — HU-31

**Dado** requerimientos radicados y cerrados en distintas áreas y meses,
**Cuando** el analista abre «Indicadores»,
**Entonces** ve el promedio de días entre la radicación y el cierre, el caso más rápido y el más lento, cuántos están cerrados y cuántos abiertos, y el desglose por área y por mes de cierre.

**Flujo alternativo:** un requerimiento abierto no tiene días de atención y no distorsiona el promedio: se informa aparte como abierto. Sin datos, la pantalla muestra guiones y un mensaje, no un error. Un solicitante recibe 403 y un visitante sin sesión es enviado al ingreso.

**Criterios de aceptación**
- Los promedios se calculan sobre el detalle, nunca promediando promedios mensuales.
- Las vistas analíticas son de solo lectura.
- La pantalla de la aplicación y el tablero de Power BI dan las mismas cifras, porque leen las mismas vistas.

**Cubierto por:** `TiempoAtencionAnaliticaTests` (4), `IndicadoresServicioTests` (2) e `IndicadoresVistaWebTests` (4).

---

## CP-S3-04 · Indicador de tasa de devolución — HU-32

**Dado** requerimientos radicados, algunos devueltos al solicitante al menos una vez,
**Cuando** el analista abre «Indicadores»,
**Entonces** ve la tasa global de devolución (devueltos al menos una vez ÷ radicados), cuántos fluyeron sin devolución y el desglose por área y por mes de radicación.

**Flujo alternativo:** sin requerimientos radicados, la tasa no se calcula: no hay división por cero y la pantalla lo indica.

**Criterios de aceptación**
- Un requerimiento devuelto dos veces cuenta una sola vez en la tasa.
- Las áreas se ordenan de mayor a menor tasa.
- Las vistas analíticas son de solo lectura.

**Cubierto por:** `TasaDevolucionAnaliticaTests` (3) e `IndicadoresDevolucionServicioTests` (2).

---

## CP-S3-05 · Actualización programada del tablero — HU-33

**Dado** el servidor de producción con la tarea programada instalada,
**Cuando** llegan las 6:00 a. m.,
**Entonces** se regeneran los seis CSV que lee el tablero de Power BI, se arma un paquete `.zip` con ellos y queda registrada la fecha de la actualización. Al abrir «Indicadores», el analista ve «Última actualización: …» y el botón «Descargar datos (.zip)».

**Flujo alternativo:**
- **Si la actualización falla**, se conservan completos los datos del día anterior: los CSV nuevos se escriben primero en una carpeta aparte y solo reemplazan a los anteriores cuando salieron todos. Indicadores muestra un aviso con la fecha del fallo y la fecha de los datos que siguen disponibles, y el fallo queda en el registro de la tarea. La aplicación sigue funcionando.
- **Antes de la primera corrida**, la página dice que los datos aún no se han generado y no ofrece descarga (la dirección directa responde 404).
- **Un solicitante** que intenta descargar el paquete recibe 403.

**Criterios de aceptación**
- Todos los días a las 6:00 a. m. se regeneran los datos del tablero sin que nadie intervenga.
- Cada corrida deja constancia de la fecha y el resultado. Si falla, se conservan los datos anteriores completos.
- Un fallo no interrumpe la aplicación y queda en el registro.
- Indicadores muestra la fecha de la última actualización y avisa si la última corrida falló.
- Analista y Administrador pueden descargar los datos en `.zip`. Los demás perfiles no.

**Cubierto por:** `ActualizacionTableroTests` (10), `ComandoActualizarTableroTests` (3) y `EstadoTableroVistaWebTests` (6). Entre ellas, `test_si_falla_quedan_completos_los_datos_anteriores` y `test_la_tarea_programada_corre_todos_los_dias`; esta última revisa que el archivo `despliegue/crontab` tenga la tarea diaria con su registro.

**Ejecución manual:** al desplegar, la primera corrida en el servidor respondió `Tablero actualizado (2026-11-04 01:08) en /srv/via-compras/analitica`. Antes, en desarrollo, se provocó un fallo real (base sin migrar) y se comprobó el aviso en Indicadores y la descarga del `.zip`.

---

## CP-S3-06 · Configuración de producción — Despliegue

**Dado** las variables de entorno del servidor (`DEBUG=False`, dominio propio, `USAR_HTTPS=True`),
**Cuando** se ejecuta el chequeo de despliegue de Django y se reúnen los estáticos,
**Entonces** el chequeo pasa sin ningún aviso de seguridad, y los estáticos se reúnen con su versión comprimida.

**Flujo alternativo:** sin `USAR_HTTPS`, que es el valor por defecto, no se fuerza HTTPS ni se exigen cookies seguras, de modo que el desarrollo local sigue funcionando por `http://localhost`.

**Criterios de aceptación**
- `manage.py check --deploy` sin avisos.
- `collectstatic` funciona y deja los archivos comprimidos.
- Los errores 500 quedan registrados aunque `DEBUG` esté apagado.

**Cubierto por:** `ConfiguracionProduccionTests` (4 pruebas). Corren en cada *pull request*, así que una configuración de producción rota se detecta antes de llegar al servidor.

---

## CP-S3-07 · Verificación del sitio en producción — Despliegue

Caso manual, ejecutado sobre **https://100-59-66-253.sslip.io** al terminar el despliegue del 4 de noviembre de 2026.

| # | Paso | Resultado esperado | Resultado |
|---|---|---|---|
| 1 | Abrir `https://100-59-66-253.sslip.io` | Portada con candado, logo y estilos | ✅ `200 OK`, carga completa |
| 2 | Abrir `http://100-59-66-253.sslip.io` | Redirige a HTTPS | ✅ `301 Moved Permanently` |
| 3 | Estado del servicio de la aplicación | `active` | ✅ |
| 4 | Respaldo manual de la base | Se crea el archivo de respaldo | ✅ `via-20261104-011853-manual.dump` |
| 5 | Primera actualización del tablero | `Tablero actualizado` | ✅ |
| 6 | Tareas programadas instaladas | Respaldo 2:30 a. m. y tablero 6:00 a. m. | ✅ |
| 7 | Ingresar con la cuenta de administrador y cargar un área y un centro de costo de prueba en `/admin` | Panel de administración operativo | ☐ |
| 8 | Ingresar como `alejandra.silva` y radicar un requerimiento con una foto | Confirmación con consecutivo `REQ-2026-0001` | ☐ |
| 9 | Ingresar como `sergio.quintero` y abrir la ficha y la foto desde la bandeja | El requerimiento aparece y la foto abre | ☐ |
| 10 | Como `sergio.quintero`, abrir Indicadores | Fecha de actualización del tablero y botón de descarga | ☐ |

---

_[[Casos-de-Prueba-Sprint-1]] · [[Casos-de-Prueba-Sprint-2]] · [[Estrategia-de-Pruebas-Automaticas]] · [[Despliegue-en-AWS]]_
