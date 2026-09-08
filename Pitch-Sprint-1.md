# Pitch Sprint 1

Guion de la review del Sprint 1 con el cliente y de la sustentación ante los profesores. Todas las cifras salen del repositorio y las issues, y se pueden verificar en vivo.

**Duración sugerida:** 12 minutos de pitch + demo, 5 de preguntas.

---

## 1. El punto de partida

> Hoy un requerimiento de compra en Coinogas se diligencia en un Excel, viaja por correo y alguien lo vuelve a digitar en la sábana.

Tres consecuencias que el cliente nos describió el 24 de julio:

- **Se pierde la trazabilidad.** Compras no tiene un registro consultable de lo que se pidió originalmente.
- **Se arrastran errores.** Reutilizar un formato viejo trae especificaciones que ya no aplican — el caso del Fluke 725 que nos contaron.
- **Se frena la cotización.** Un formato incompleto no se puede cotizar, y el Excel no impide enviarlo incompleto.

El cliente resumió el proceso actual en dos palabras: **tedioso y desgastante**.

---

## 2. Objetivo del Sprint 1

> Entregar el formulario digital de radicación con validación de campos obligatorios, soporte para múltiples ítems y persistencia en base de datos —sustituyendo el diligenciamiento del Excel para el flujo básico del solicitante— y exponer sobre esa información las vistas de solo lectura y el tablero inicial de indicadores en Power BI.

El objetivo tiene **dos mitades**: la radicación y la analítica. Conviene decirlo de entrada, porque el resultado del sprint es distinto en cada una.

---

## 3. Qué funciona hoy — recorrido de la demo

Este es el corazón del pitch. Se muestra en vivo, en este orden.

### Paso 1 · El formulario reemplaza al Excel

Abrir `/requerimientos/nuevo/`. Es el ADM-F-22, campo por campo: encabezado, justificación, prioridad, fecha requerida y la tabla de ítems.

**Qué decir:** conservamos la estructura del formato institucional a propósito. Nadie tiene que reaprender el procedimiento; lo que cambia es que ahora el sistema se hace cargo de lo que antes dependía de la disciplina de cada persona.

### Paso 2 · El sistema impide radicar incompleto

Enviar el formulario vacío. Se resalta cada campo faltante con un mensaje que dice qué se espera, y **lo que ya estaba diligenciado no se pierde**.

**Qué decir:** el formato pide al pie no dejar espacios vacíos. Eso era una instrucción escrita que nadie podía hacer cumplir; ahora es una regla que el sistema aplica. Y no solo en el navegador: si alguien envía la petición por fuera del formulario, el servidor la rechaza igual.

### Paso 3 · Varios ítems en una sola solicitud

Agregar dos o tres ítems con cantidad, unidad, descripción y especificaciones técnicas. Marcar uno como *requiere calibración*. Poner precio a uno solo.

**Qué decir:** el total se calcula solo y avisa cuando es parcial porque falta algún precio. Las marcas de calibración y reembolsable viajan con el ítem, porque cambian la forma de comprarlo.

### Paso 4 · El borrador (el momento que más conecta)

Con el formulario a medio llenar, clic en **Guardar borrador**. Cerrar la página. Volver a abrirla.

**Qué decir:** vuelve todo — el encabezado y los ítems con sus especificaciones y sus marcas. Si lo interrumpen a mitad de un requerimiento, no pierde el trabajo. Es lo más cercano a lo que hoy hace la gente guardando el Excel a medias, pero sin el archivo suelto en el escritorio.

### Paso 5 · Radicar y el consecutivo

Completar y radicar. Aparece **REQ-2026-0001**.

**Qué decir:** cada requerimiento recibe un número único e irrepetible. Ese número es la referencia con la que el solicitante puede preguntar por su solicitud, y lo genera la base de datos de forma que dos personas radicando al mismo tiempo nunca reciben el mismo. Recargar la pantalla no crea un duplicado.

### Paso 6 · La confirmación

Se muestra el consecutivo destacado, el resumen del requerimiento, **cuántos ítems se radicaron**, el detalle de cada uno y el total estimado.

### Paso 7 · El correo a compras

Mostrar el correo que llegó al área de compras.

**Qué decir:** el analista se entera sin tener que entrar a revisar el sistema, y el correo ya trae todo lo que necesita para salir a cotizar: los ítems, sus especificaciones, cuáles requieren calibración y el total estimado. Aquí es donde desaparece la doble digitación.

---

## 4. Los números del sprint

| | Historias | Story points |
|---|---:|---:|
| Comprometido | 12 | 40 |
| **Entregado del compromiso** | **10** | **30** |
| No entregado | 2 | 10 |
| Adelantado de sprints siguientes | 5 | 18 |
| **Total entregado** | **15** | **48** |

Se entregaron **48 puntos sobre una capacidad comprometida de 40**. Cinco historias que estaban planeadas para el Sprint 2 o para el backlog posterior ya están funcionando: marcas de calibración y reembolsable (HU-08), especificaciones técnicas (HU-09), cálculo de totales (HU-10), guardar borrador (HU-18) y notificación por correo (HU-19).

Otras cifras verificables:

- **16 pull requests** fusionados, cada uno revisado y con el pipeline en verde.
- **114 pruebas automatizadas** corriendo sobre PostgreSQL en cada integración.
- **7 migraciones** de base de datos versionadas.

---

## 5. Lo que quedó pendiente

Hay que decirlo sin rodeos: **la mitad analítica del objetivo del sprint no se entregó**.

| Historia | Estado | Por qué |
|---|---|---|
| HU-29 · Vistas analíticas y acceso de solo lectura | No iniciada | 5 pts |
| HU-30 · Tablero inicial de indicadores en Power BI | No iniciada | 5 pts |

**Qué decir:** en el planning definimos estas dos historias como el margen de maniobra del alcance, precisamente porque un tablero no se puede construir antes de que existan datos que mostrar. El flujo de radicación se llevó el esfuerzo y creció más de lo previsto —de ahí las cinco historias adelantadas—, y la analítica se corrió al Sprint 2. La decisión fue consciente, no un descuido, pero el objetivo del sprint quedó cumplido a medias.

**Punto abierto con el cliente:** sigue sin confirmarse si Coinogas cuenta con licencias de Power BI y quién será responsable de publicar y mantener el tablero. Es un bloqueante real para HU-30 y conviene resolverlo antes del Sprint 2.

---

## 6. Calidad del software

Para la parte técnica de la sustentación. El detalle completo está en [Calidad del Software](Calidad-del-Software).

| Elemento | Qué mostrar |
|---|---|
| Estándar de nombramiento | PEP 8 + guía de Django, **enforzado por las reglas `N` de Ruff**, no por acuerdo verbal |
| Análisis estático | `ruff check .` en modo estricto: errores, imports, seguridad, complejidad |
| Formateador | `ruff format` — corrección automática de lo estético |
| Seguridad | Reglas `S` (Bandit) sobre el código propio y `pip-audit` sobre las dependencias |
| Estrategia de ramas | GitHub Flow: una rama por historia, PR con `Closes #N`, revisión de pares |
| Pipeline | GitHub Actions en cada push y cada PR, con PostgreSQL real |

**Anécdota que vale la pena contar:** fue la regla de seguridad de Ruff la que detectó la `SECRET_KEY` y la contraseña de base de datos escritas dentro de `settings.py`. Se movieron a variables de entorno. La herramienta encontró algo que la revisión humana había dejado pasar.

---

## 7. Qué sigue

**Sprint 2** — recuperar la analítica pendiente (HU-29, HU-30) y abrir el flujo del área de compras: bandeja centralizada, filtros, ficha completa y gestión de estados. Más las evidencias fotográficas, que es la otra pieza que el cliente pidió.

**Decisión que necesitamos del cliente:** confirmar la disponibilidad de Power BI y el responsable del tablero.

---

## 8. Guion sugerido

| Min | Bloque | Quién |
|---:|---|---|
| 0–2 | El problema y el objetivo del sprint | Product Owner |
| 2–8 | Demo del recorrido completo (pasos 1 a 7) | Quien tenga el ambiente listo |
| 8–10 | Números, y lo que quedó pendiente sin adornos | Product Owner |
| 10–12 | Calidad del software y qué sigue | Responsable de calidad |
| 12–17 | Preguntas | Todos |

**Recomendación:** dejar el ambiente cargado y con los catálogos sembrados *antes* de empezar, y tener un requerimiento ya radicado por si algo falla en vivo. La demo del borrador (paso 4) y la del correo (paso 7) son las que más impresionan a un cliente que hoy trabaja con Excel y correo: mostrarlas completas aunque haya que recortar otra cosa.

---

_Última actualización: 8 de septiembre de 2026. Las cifras se pueden reproducir filtrando las Issues por el milestone «Sprint 1 - Radicación y analítica base»._
