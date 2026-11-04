# Informe de cierre del proyecto

VIA Compras · Sistema de radicación digital de requerimientos de compra para Coinogas S.A. E.S.P.
Proyecto Integrador 2 · Universidad EAFIT · Tres sprints, julio a noviembre de 2026.

Todas las cifras de este informe se pueden verificar en el repositorio y en las issues.

---

## 1. Resumen ejecutivo de funcionalidades implementadas

### El problema que se atacó

Coinogas radicaba sus requerimientos de compra diligenciando a mano el formato **ADM-F-22** en Excel y enviándolo por correo. El área de compras volvía a transcribir esa información a un archivo consolidado al que llamaban *la sábana*. El cliente describió el proceso como «tedioso y desgastante», con cuatro consecuencias concretas: sin trazabilidad, con errores por reutilizar formatos viejos, con doble digitación, y con la cotización frenada cada vez que llegaba un formato incompleto.

### Lo que quedó funcionando

**Radicación — el formulario que reemplaza el Excel**

- Formulario que replica la estructura del ADM-F-22 vigente: encabezado, justificación, prioridad y fecha requerida.
- Tabla de **múltiples ítems** por requerimiento, con cantidad, unidad de medida, descripción, especificaciones técnicas y precio de referencia opcional.
- Marcas por ítem de **requiere calibración** y **compra reembolsable**, que cambian la forma de comprar.
- **Cálculo automático de totales**, con aviso explícito cuando el total es parcial por faltar algún precio.
- **Adjuntos**: fotografías y documentos de soporte, con captura directa desde la cámara del móvil.
- **Proveedores sugeridos** (hasta tres) y **productos sustitutos**.

**Validación y trazabilidad**

- **Ningún campo del formato se puede dejar vacío.** La instrucción que el formato pedía por escrito pasó a ser una regla que el sistema hace cumplir, validada en el servidor y no solo en el navegador.
- **Consecutivo único de radicación** con formato `REQ-<año>-NNNN`, generado con bloqueo de fila dentro de una transacción: dos radicaciones simultáneas nunca reciben el mismo número.
- **Confirmación en pantalla** con patrón Post/Redirect/Get, de modo que recargar no duplica el requerimiento.
- **Guardado de borrador** que conserva encabezado e ítems si al solicitante lo interrumpen.
- **Aviso de confirmación** antes de enviar, para que nadie radique por error.

**Notificaciones**

- Correo automático al **área de compras** con el detalle completo de los ítems, sus especificaciones y las marcas, de modo que pueda cotizar sin volver a digitar nada.
- Correo de confirmación al **solicitante** con su consecutivo.
- Ninguno de los dos puede tumbar la radicación: si el servidor de correo falla, el requerimiento queda guardado y el fallo se registra en el log.

**Gestión del área de compras**

- **Bandeja centralizada** con todo lo radicado, filtrable por estado, área, prioridad y rango de fechas, y ordenable para decidir qué atender primero.
- **Ficha completa** de cada requerimiento con sus ítems, especificaciones y adjuntos.
- **Gestión de estados** con bitácora, validando cada transición contra el estado que hay en la base de datos.
- **Devolución con observaciones**: compras indica qué falta, el solicitante lo ve destacado, lo corrige y lo reenvía. Con esto se cierra el circuito completo.
- **Exportación a Excel** de la bandeja, con los mismos filtros que hay en pantalla.
- **Bitácora de cambios** de todo el sistema para el administrador: quién cambió qué y cuándo, con filtros.

**Consulta y analítica**

- **Histórico del solicitante** con búsqueda por consecutivo o por lo que pidió, y el estado de cada solicitud.
- **Vistas analíticas de solo lectura** con un rol de base de datos restringido, para que el reporteo no toque las tablas transaccionales.
- **Tablero de indicadores** con volumen por mes, distribución por área y por prioridad, y filtros de fecha y área.
- **Indicadores de tiempo de atención y tasa de devolución**, expuestos también dentro de la aplicación.
- **Actualización programada del tablero**: todos los días a las 6:00 a. m. se regeneran los datos de Power BI, sin perder los anteriores si una corrida falla.

**Acceso**

- Tres perfiles que replican los roles reales: solicitante, analista de compras y administrador, cada uno con acceso solo a lo que su cargo requiere.

**Despliegue**

- En línea en **[https://100-59-66-253.sslip.io](https://100-59-66-253.sslip.io)**, sobre AWS EC2 con HTTPS, respaldo diario automático de la base y actualización con vuelta atrás si algo falla. Detalle en [[Despliegue-en-AWS]].

### Lo que quedó fuera del alcance

Por acuerdo explícito con el cliente, registrado desde el Sprint 0: sistema propio de autenticación con gestión de usuarios a la medida (se resuelve con el panel de Django), base de datos maestra de proveedores, flujos de aprobación jerárquica, e integración con el ERP o el sistema contable.

---

## 2. Evidencias de pruebas y calidad

### Pruebas automatizadas

| | |
|---|---|
| Pruebas automatizadas | **424** |
| Motor sobre el que corren en integración | PostgreSQL (el mismo de producción) |
| Momento en que se ejecutan | En cada *push* y en cada *pull request* |
| Condición para fusionar a `main` | Las 424 en verde |

Las pruebas no corren sobre SQLite en integración, sino sobre PostgreSQL real, porque el bloqueo de filas que garantiza la unicidad del consecutivo solo existe en el motor definitivo. La prueba de concurrencia lanza diez hilos radicando al mismo tiempo y verifica que salgan diez consecutivos distintos.

### Análisis estático y seguridad

| Herramienta | Qué cubre |
|---|---|
| **Ruff** (linter) | Errores lógicos, imports, complejidad, sintaxis obsoleta y buenas prácticas de Django |
| **Ruff** (reglas `N`) | Estándar de nombramiento PEP 8, **enforzado por la herramienta** y no por acuerdo verbal |
| **Ruff** (reglas `S`) | Análisis de seguridad del código propio, equivalente a Bandit |
| **Ruff** (formateador) | Formato uniforme, corrección automática |
| **pip-audit** | Vulnerabilidades conocidas en las dependencias |
| **pre-commit** | Ejecuta lo anterior antes de cada commit |

**Hallazgo registrado durante el Sprint 1:** la regla de seguridad de Ruff detectó la `SECRET_KEY` y la contraseña de base de datos escritas dentro de `settings.py`. Ambas se movieron a variables de entorno.

### Gestión técnica del repositorio

| | |
|---|---|
| Pull requests fusionados | **41** |
| Estrategia de ramas | GitHub Flow: una rama por historia, PR con `Closes #N` |
| Protección de `main` | Sin commits directos · 1 aprobación de par · 3 checks en verde · aplica también a administradores |
| Migraciones de base de datos versionadas | 14 |

### Pruebas funcionales y de usabilidad

- **Casos de prueba funcionales** diseñados en formato BDD (Dado / Cuando / Entonces) y asociados a sus historias de usuario, documentados por sprint en la Wiki.
- **Protocolo de pruebas de usabilidad** diseñado en el Sprint 2 y ejecutado en el Sprint 3 con usuarios finales. Resultados y análisis en [[Resultados-de-Pruebas-de-Usabilidad]].

---

## 3. Informe final de riesgos

Detalle completo del inventario, la matriz de probabilidad e impacto, la matriz RACI y las estrategias en [[Caso-de-Negocio-Finanzas-Riesgos-y-Viabilidad]].

### Cómo quedó cada riesgo

| Código | Riesgo | Estado final |
|---|---|---|
| R1 | Adopción parcial del sistema | Mitigado |
| R2 | Ausencia de línea base de la operación | Mitigado parcialmente |
| R3 | Dependencia de licenciamiento de terceros | **Cerrado** |
| R4 | Colisión de migraciones de base de datos | Mitigado |
| R5 | Concentración de permisos del repositorio | **Aceptado** |
| R6 | Falla del servidor de correo | **Cerrado** |
| R7 | Pérdida de evidencias de ceremonias | Mitigado parcialmente |
| R8 | Indisponibilidad del entorno desplegado | Mitigado |
| R9 | Pérdida de datos por ausencia de respaldo | Mitigado parcialmente |
| R10 | Rotación del equipo tras la entrega | Mitigado |

### Los que se materializaron durante el proyecto

Cinco de los riesgos identificados se materializaron durante la ejecución del proyecto:

- **R3 · Licenciamiento.** El cliente confirmó que no cuenta con licencias de Power BI. Se resolvió construyendo el tablero con Power BI Desktop, que es gratuito, y exponiendo además los mismos indicadores dentro de la aplicación. Sin costo adicional y sin impacto en el cronograma.
- **R4 · Migraciones.** Ocurrió al trabajar en paralelo. Se resolvió con un orden explícito de trabajo y la práctica de actualizar antes de generar una migración.
- **R2 · Línea base.** Las cifras del proceso actual nunca llegaron. Se compensó haciendo que el sistema produzca su propia medición desde el primer día.
- **R5 · Permisos.** Se comprobó que no tiene solución en un repositorio de cuenta personal. Se aceptó conscientemente y se dejó la recomendación.
- **R7 · Evidencias.** El registro de ceremonias quedó por debajo de lo deseable. Se estableció la cadencia y la estructura para registrarlas.

### Riesgo residual que se tolera

**R9 · Pérdida de datos por ausencia de respaldo** es el de mayor severidad de la matriz: poco probable, pero de impacto catastrófico, porque una vez la operación abandona el Excel el sistema pasa a ser el único registro del histórico de compras.

Con el despliegue pasó de abierto a **mitigado parcialmente**: el servidor respalda la base todos los días a las 2:30 a. m., conserva los últimos diez respaldos y hace uno más antes de cada actualización. Lo que falta para cerrarlo es copiar los respaldos **fuera del servidor**, porque hoy, si se pierde la instancia, se pierden con ella, y **probar una restauración completa**. Se tolera para la entrega académica porque el entorno no contiene todavía datos de producción. **No debe tolerarse en la operación real**, y es la recomendación principal de este informe.

**R5 · Concentración de permisos** se acepta por una limitación de la plataforma, no por decisión: GitHub solo admite varios administradores en repositorios de Organización. Si el sistema entra en mantenimiento real, el repositorio debe migrarse a Organización.

---

## 4. Métricas del proyecto

### Entrega por sprint

| Sprint | Comprometido | Entregado | Observación |
|---|---:|---:|---|
| Sprint 1 · Radicación y analítica base | 12 historias · 40 pts | **10 historias · 30 pts** | La capa analítica se trasladó al Sprint 2 por decisión de alcance |
| Sprint 2 · Gestión, evidencias y consulta | 13 historias · 47 pts | **17 historias · 62 pts** | Se entregó por encima del compromiso |
| Sprint 3 · Producto final | 5 historias · 21 pts | **5 historias · 21 pts** | Se entregó todo lo comprometido, más el despliegue en AWS |

### Acumulado del proyecto

| | |
|---|---:|
| Historias en el backlog del producto | 37 |
| **Historias entregadas** | **36** |
| Story points del backlog | 124 |
| **Story points entregados** | **121** |
| Pruebas automatizadas | 424 |
| Pull requests fusionados | 41 |
| Migraciones versionadas | 14 |
| Épicas cubiertas | 7 |

**Se entregó el 98% de los story points del backlog del producto**, con un backlog cerrado y trazable: cada historia tiene su épica, su prioridad, su estimación, su responsable y su sprint.

---

## 5. Recomendaciones

Ordenadas por lo que más importa resolver primero.

**1 · Completar la política de respaldo de la base de datos.** Es el riesgo de mayor impacto. El respaldo diario ya existe en el servidor (ver [[Despliegue-en-AWS]]); falta copiarlo fuera de él, por ejemplo a un bucket de S3, y verificar una restauración completa antes de que la operación abandone el Excel. Responsable sugerido: área de tecnología de Coinogas junto con quien opere la nube.

**2 · Obtener las cifras de la operación actual.** Cuántos requerimientos se radican al mes, cuánto toma la transcripción y cuántos se devuelven por estar incompletos. Sin esa línea base no se puede expresar la mejora en pesos. Los indicadores del sistema empiezan a producir el dato desde el primer mes, pero hace falta el punto de partida para comparar.

**3 · Migrar el repositorio a una Organización de GitHub.** Permite varios administradores y elimina la concentración de permisos (R5). Es un cambio de configuración, no de código.

**4 · Acompañar la adopción las primeras semanas.** El mayor riesgo operativo no es técnico: es que algunos sigan enviando el Excel por correo. El manual de usuario y el acompañamiento del área de compras durante las primeras radicaciones son lo que decide si el sistema reemplaza al proceso viejo o convive con él.

**5 · Atender los hallazgos de las pruebas de usabilidad.** Los ajustes sencillos se aplicaron antes de la entrega; los que exijan más trabajo quedaron registrados como historias de usuario para un eventual Sprint 4.

**6 · Retomar el backlog pendiente cuando haya capacidad.** Queda 1 historia sin entregar de las 37 del producto: HU-27, parametrización de áreas y prioridades (3 puntos, prioridad media). No es condición para operar: hoy esos catálogos se mantienen desde el panel de administración.

---

_[[Caso-de-Negocio-V2]] · [[Caso-de-Negocio-Finanzas-Riesgos-y-Viabilidad]] · [[Calidad-del-Software]] · [[Resultados-de-Pruebas-de-Usabilidad]] · [[Manual-de-Usuario]] · [[Despliegue-en-AWS]] · [[Casos-de-Prueba-Sprint-3]]_
