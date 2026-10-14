# Tablero de indicadores (HU-30)

Qué debe mostrar el tablero, de dónde salen los datos, cómo conseguir datos para construirlo y qué parte depende de una decisión del cliente.

La conexión a la base de datos y el diccionario de campos están en [[Analitica-Diccionario-de-Vistas]]; aquí no se repiten.

---

## 1. Qué debe mostrar

Los criterios de aceptación de la issue, traducidos a visuales concretos y a los campos que lee cada uno:

| Criterio de aceptación | Visual | Campos de `analitica_requerimientos` |
|---|---|---|
| Número de requerimientos radicados por mes | Barras o línea, eje X por mes | `anio_solicitud`, `mes_solicitud` |
| Distribución por área solicitante | Barras horizontales | `area` |
| Distribución por nivel de prioridad | Anillo o barras apiladas | `prioridad` |
| Filtrar por rango de fechas y por área sin recargar | Segmentadores (*slicers*) | `fecha_solicitud`, `area` |
| Los datos coinciden con la bandeja para el mismo periodo | — | Se verifica contra la bandeja de la aplicación |

Vale la pena agregar dos tarjetas de resumen, aunque no las pida el criterio: **total de requerimientos** y **total estimado** (`total_estimado`). Son lo primero que mira un analista al abrir un tablero.

### Comprobación de que los datos están

Las tres agregaciones salen directo de la vista. Verificado sobre la base local:

```sql
-- Volumen por mes
SELECT anio_solicitud, mes_solicitud, COUNT(*)
FROM analitica_requerimientos GROUP BY 1, 2 ORDER BY 1, 2;

-- Por área
SELECT area, COUNT(*) FROM analitica_requerimientos GROUP BY 1 ORDER BY 2 DESC;

-- Por prioridad
SELECT prioridad, COUNT(*) FROM analitica_requerimientos GROUP BY 1;
```

---

## 2. Datos para construir el tablero

El sistema todavía no está en producción, así que no hay datos reales. Y con los dos o tres requerimientos que uno crea probando a mano —todos de la misma área y la misma prioridad— las gráficas de distribución salen con **una sola barra**, que no sirve ni para diseñar el tablero ni para sustentarlo.

Para eso está el comando `sembrar_demo`:

```bash
python manage.py sembrar_demo --cantidad 40 --meses 6
```

Genera requerimientos repartidos entre cinco áreas, las tres prioridades y varios meses del año en curso, con ítems que a veces traen precio y a veces no —para que también se vea el aviso de total parcial de HU-10—. Al terminar imprime el reparto que sembró.

Para quitarlos:

```bash
python manage.py sembrar_demo --limpiar
```

Tres cosas que conviene saber:

- **Solo corre con `DEBUG=True`.** Si `DEBUG` está en `False`, el comando se niega: son datos falsos y no pueden entrar por accidente a un entorno real. Hay un `--forzar` para el caso en que de verdad se quiera.
- **Las cuentas que crea llevan el prefijo `demo.`**, y es lo que permite borrar después solo lo sembrado sin tocar nada real.
- **Con `--semilla N` sale siempre el mismo conjunto**, útil si se quiere que el tablero de la sustentación se vea igual cada vez que se levanta el ambiente.

> El comando no agrega migraciones ni toca el modelo: solo inserta filas.

---

## 3. Dónde vive el archivo del tablero

El `.pbix` se versiona en el repositorio, en `analitica/tablero-indicadores.pbix`.

Para abrirlo hace falta **Power BI Desktop** (Windows). Al abrirlo pide las credenciales de la base de datos, porque el archivo guarda el modelo y los visuales pero no la contraseña: se usan las del rol de solo lectura descrito en [[Analitica-Diccionario-de-Vistas]].

> Un `.pbix` es un archivo binario: Git no puede mostrar diferencias ni fusionar dos versiones. Si dos personas lo editan a la vez, una de las dos pierde el trabajo. Mientras sea una sola persona la que lo mantiene no hay problema, pero conviene avisar en el canal del equipo antes de tocarlo.

---

## 4. Lo que necesita licencia y lo que no

Esto es lo que estaba frenando la historia, y conviene tenerlo claro porque son dos cosas distintas:

| | ¿Necesita licencia de pago? |
|---|---|
| Descargar y usar Power BI Desktop | No, es gratuito |
| Construir el modelo, los visuales y los filtros | No |
| Guardar el `.pbix` y subirlo al repositorio | No |
| Abrir el `.pbix` desde otro computador con Desktop | No |
| **Publicar el tablero en el servicio de Power BI y compartirlo por web** | **Sí (Pro o PPU)** |

**Ninguno de los criterios de aceptación de HU-30 exige el servicio en línea.** Los cuatro se cumplen con Power BI Desktop y el archivo en el repositorio.

La pregunta abierta con el cliente —punto 1 de [[Acuerdos-con-el-Cliente]]— solo decide una cosa: si Coinogas quiere además ver el tablero **en línea**, sin abrir el archivo. Eso sí requiere licencias y un responsable que lo publique y lo mantenga.

> Conviene confirmar los términos de licenciamiento vigentes de Microsoft al momento de la entrega, porque cambian.

---

## 5. Si el cliente no tiene licencias

El plan alternativo no es quedarse sin indicadores: es construirlos **dentro de la aplicación**, sobre las mismas dos vistas de HU-29. La capa de datos no cambia; cambia solo quién pinta las gráficas.

Costos y beneficios de cada camino:

| | Power BI | Tablero en la aplicación |
|---|---|---|
| Licencias | Pro para compartir en línea | Ninguna |
| Esfuerzo de construcción | Bajo, es arrastrar y soltar | Más alto, hay que programarlo |
| Quién lo puede modificar | Quien tenga Desktop | Solo el equipo de desarrollo |
| Acceso del cliente | Archivo o servicio en línea | Entrando al sistema, que ya usa |

Si se toma el segundo camino, hay que reescribir la issue: dejaría de ser «tablero en Power BI» y pasaría a ser «pantalla de indicadores», con los mismos cuatro criterios de aceptación.

---

_Relacionado: [[Analitica-Diccionario-de-Vistas]] · [[Acuerdos-con-el-Cliente]]_
