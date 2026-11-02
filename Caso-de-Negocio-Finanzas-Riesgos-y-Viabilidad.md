# Caso de Negocio · Secciones finales

Secciones 4, 5 y 6 del Caso de Negocio, cerradas para la entrega final del Sprint 3. Las secciones 1 a 3 están en [[Caso-de-Negocio-V2]].

> **Sobre las cifras.** El proyecto es académico y no tuvo presupuesto real ejecutado: las tablas de la sección 4 son **estimaciones** y cada una declara la base sobre la que se calculó. Donde no hay un dato verificable, se dice.

---

# 4. Finanzas

## 4.1 Presupuesto de pre-operación

Lo que costaría llevar VIA Compras desde cero hasta ponerlo en producción, valorando a precio de mercado el trabajo que el equipo hizo como proyecto académico.

**Base de cálculo:** cuatro desarrolladores durante tres sprints de tres semanas (nueve semanas, ~360 horas por persona a medio tiempo). La tarifa usada es la de un desarrollador junior en Colombia, estimada en **$35.000 COP/hora**; debe validarse contra las tarifas reales de Coinogas o de un proveedor de desarrollo.

| Rubro | Unidad | Costo unitario | Cantidad | Subtotal |
|---|---|---:|---:|---:|
| **PERSONAL** | | | | |
| Desarrollo (4 personas × 9 semanas × 20 h/sem) | hora | $35.000 | 720 | **$25.200.000** |
| Product Owner / gestión (incluido en lo anterior) | — | — | — | $0 |
| **EQUIPOS** | | | | |
| Equipos de desarrollo (propios del equipo) | unidad | $0 | 4 | **$0** |
| **LICENCIAS Y ACTIVOS DIGITALES** | | | | |
| Python, Django, PostgreSQL, Bootstrap, Ruff | licencia | $0 | — | **$0** |
| Power BI Desktop | licencia | $0 | 1 | **$0** |
| Repositorio y CI (GitHub, plan gratuito para repositorio público) | mes | $0 | 3 | **$0** |
| **TRANSPORTE** | | | | |
| Desplazamientos a sesiones con el cliente | trayecto | $12.000 | 4 | **$48.000** |
| **REGISTRO DE PROPIEDAD INTELECTUAL** | | | | |
| Registro de soporte lógico ante la DNDA | trámite | $0 | 1 | **$0** |
| **PUBLICIDAD** | | | | |
| No aplica: desarrollo a la medida para un cliente único | — | — | — | **$0** |
| | | | **TOTAL** | **$25.248.000** |

**Lo que explica que el total sea casi todo personal:** el proyecto se construyó íntegramente sobre software libre. Django, PostgreSQL, Bootstrap, Ruff y las GitHub Actions no cuestan licencia, y Power BI Desktop es gratuito. El registro de soporte lógico ante la Dirección Nacional de Derecho de Autor no tiene costo para el trámite en línea. **No hay un solo peso de licenciamiento en el presupuesto**, y esa fue una decisión de arquitectura, no una casualidad.

## 4.2 Presupuesto de operación

### Costos fijos

Se mantienen independientes del número de requerimientos radicados.

| Rubro | Valor mensual | Base de la estimación |
|---|---:|---|
| Servidor de aplicación en nube pública | $60.000 | Instancia pequeña tipo `t3.micro` o equivalente |
| Base de datos PostgreSQL administrada | $90.000 | Instancia gestionada de entrada |
| Almacenamiento de adjuntos | $15.000 | 20 GB de almacenamiento de objetos |
| Dominio y certificado TLS | $5.000 | Dominio anual prorrateado; certificado gratuito |
| Correo saliente (SMTP) | $0 | Cuenta corporativa existente de Coinogas |
| Mantenimiento correctivo | $700.000 | 20 horas/mes a la tarifa de la sección 4.1 |
| **Total mensual** | **$870.000** | |

> El mantenimiento es el 80% del costo fijo. La infraestructura de una aplicación de este tamaño es barata; lo que cuesta es que alguien la atienda.

### Costos variables

Asociados al volumen de uso.

| Rubro | Valor por unidad | Observación |
|---|---:|---|
| Almacenamiento adicional de adjuntos | $750 / GB-mes | Fotografías y documentos de soporte (HU-11, HU-12) |
| Transferencia de datos saliente | $400 / GB | Descarga de adjuntos y consultas al tablero |
| Correos transaccionales | $0 | Dentro del cupo de la cuenta corporativa |
| Usuario adicional del sistema | $0 | No hay licenciamiento por usuario |

**El costo variable por requerimiento es prácticamente nulo.** Un requerimiento con tres fotografías ocupa del orden de 6 MB, lo que a los precios de arriba cuesta menos de $5 COP al mes. El sistema escala en volumen sin que el costo crezca de forma apreciable, y esa es una de las ventajas frente a una solución licenciada por usuario.

---

# 5. Riesgos

## 5.1 Inventario de riesgos

Riesgos identificados durante los tres sprints. Los marcados como **materializado** ocurrieron de verdad durante el proyecto.

| Código | Riesgo | Descripción | ¿Se materializó? |
|---|---|---|---|
| **R1** | Adopción parcial del sistema | Los solicitantes siguen enviando el formato en Excel por correo y el sistema convive con el proceso viejo, partiendo la trazabilidad en dos | No |
| **R2** | Ausencia de línea base de la operación | Sin cifras del proceso actual (requerimientos al mes, tiempo de transcripción, tasa de devolución) no hay con qué demostrar la mejora | **Sí** |
| **R3** | Dependencia de licenciamiento de terceros | El tablero de indicadores depende de Power BI, cuyo licenciamiento no estaba confirmado con el cliente | **Sí** |
| **R4** | Colisión de migraciones de base de datos | Dos personas crean migraciones de Django en paralelo, reciben el mismo número y el esquema queda inconsistente | **Sí** |
| **R5** | Concentración de permisos del repositorio | Un solo integrante tiene rol de administrador; si no está disponible, nadie puede tocar la configuración del repositorio | **Sí** |
| **R6** | Falla del servidor de correo | El SMTP no responde o está mal configurado y el aviso al área de compras no sale | No |
| **R7** | Pérdida de evidencias de ceremonias | Las reuniones ocurren pero no se registran, y no queda prueba de haberlas hecho | **Sí** |
| **R8** | Indisponibilidad del entorno desplegado | La aplicación en la nube pública se cae y el área de compras no puede radicar ni consultar | No |
| **R9** | Pérdida de datos por ausencia de respaldo | Un fallo de la base de datos borra el histórico de requerimientos radicados | No |
| **R10** | Rotación del equipo tras la entrega | Nadie del equipo original queda disponible para mantener el sistema | No |

## 5.2 Matriz de probabilidad e impacto

Ubicación de cada riesgo según la probabilidad estimada y el impacto sobre el proyecto.

| | **Despreciable** | **Marginal** | **Moderado** | **Crítico** | **Catastrófico** |
|---|---|---|---|---|---|
| **Seguro** | | | **R2** · Riesgo moderado | | |
| **Muy probable** | | **R7** · Riesgo bajo | **R4** · Riesgo moderado | **R3** · Riesgo moderado | |
| **Posible** | | **R5** · Riesgo bajo | **R1** · Riesgo moderado | **R10** · Riesgo moderado | |
| **Poco probable** | | **R6** · Riesgo bajo | | **R8** · Riesgo moderado | **R9** · Riesgo alto |
| **Raro** | | | | | |

**Lectura de la matriz.** No hay riesgos extremos. El de mayor severidad es **R9 (pérdida de datos)**: aunque es poco probable, su impacto es catastrófico porque el sistema es el único registro del histórico una vez se abandona el Excel. Los cuatro riesgos que se materializaron (R2, R3, R4, R5, R7) caen en las bandas moderada y baja, que es consistente con que ninguno comprometió la entrega.

## 5.3 Matriz RACI

Nivel de involucramiento en la gestión de riesgos. **R**: ejecuta · **A**: responde por el resultado · **C**: se consulta · **I**: se informa.

| Actividad de gestión de riesgos | Product Owner | Scrum Master | Desarrolladores | Cliente (Coinogas) | Profesores |
|---|---|---|---|---|---|
| 1. Identificar riesgos | **A** | **R** | **C** | **C** | **I** |
| 2. Analizar probabilidad e impacto | **A** | **R** | **C** | **I** | **I** |
| 3. Definir estrategias de mitigación | **A** | **R** | **C** | **C** | **I** |
| 4. Ejecutar las mitigaciones técnicas | **I** | **C** | **R/A** | **I** | **I** |
| 5. Monitorear riesgos durante el sprint | **A** | **R** | **C** | **I** | **I** |
| 6. Escalar un riesgo materializado | **R/A** | **C** | **I** | **C** | **I** |
| 7. Decidir sobre riesgos de alcance y licenciamiento | **R** | **C** | **I** | **A** | **I** |
| 8. Aceptar el riesgo residual | **R** | **C** | **I** | **A** | **I** |

**Dos filas que vale la pena explicar.** En las actividades 7 y 8 el **cliente es quien responde (A)**, no el equipo: decidir si se asume el costo de unas licencias o si se tolera un riesgo residual es una decisión de negocio de Coinogas, no técnica. El equipo recomienda y ejecuta, pero no decide. En la actividad 4 los desarrolladores son a la vez **R y A** porque las mitigaciones técnicas se ejecutan y se responden dentro del mismo rol.

## 5.4 Estrategias de mitigación

| Riesgo | Estrategia | Estado |
|---|---|---|
| **R1** Adopción parcial | El formulario replica la estructura del formato ADM-F-22 que la operación ya conoce, de modo que no exige reaprender el procedimiento. Las pruebas de usabilidad del Sprint 3 miden si se puede diligenciar sin ayuda. El manual de usuario se entrega al cliente. | Mitigado |
| **R2** Sin línea base | Se solicitaron las cifras al cliente y siguen pendientes. Mientras tanto, el sistema **produce su propia línea base**: los indicadores de tiempo de atención (HU-31) y tasa de devolución (HU-32) empiezan a medir desde el primer día de operación. | Mitigado parcialmente |
| **R3** Licenciamiento de terceros | Se preguntó al cliente y confirmó que no tiene licencias. Se resolvió construyendo el tablero con **Power BI Desktop, que es gratuito**, versionando el archivo en el repositorio. Como respaldo, los mismos indicadores se expusieron **dentro de la aplicación**, sin depender de Power BI. | **Cerrado** |
| **R4** Colisión de migraciones | Se estableció el orden de trabajo —quien crea migraciones las sube primero— y la práctica de `git pull` antes de generar una. Las tareas que no requieren migración se resuelven sin ella. Documentado en el flujo de trabajo del equipo. | Mitigado |
| **R5** Permisos concentrados | Se identificó que **no tiene solución en un repositorio de cuenta personal**: GitHub solo permite varios administradores en repositorios de Organización. La recomendación es convertir el repositorio a Organización antes de un mantenimiento real. | **Aceptado** |
| **R6** Falla del SMTP | La notificación se dispara con `transaction.on_commit` y **nunca tumba la radicación**: si el servidor de correo falla, el requerimiento queda guardado con su consecutivo, el fallo se registra en el log y el solicitante ve su confirmación igual. Hay prueba automatizada que simula el SMTP caído. | **Cerrado** |
| **R7** Pérdida de evidencias | Se definió una cadencia explícita —reunión semanal del equipo y contacto con el cliente al menos una vez por semana— y una página de la Wiki con la estructura para registrar cada ceremonia. | Mitigado parcialmente |
| **R8** Indisponibilidad del entorno | El despliegue se documenta para poder reconstruirlo, y la configuración vive en variables de entorno, de modo que levantar el servicio en otro proveedor no exige tocar código. | Mitigado |
| **R9** Pérdida de datos | **Mitigación pendiente.** Requiere una política de respaldo periódico de la base de datos en el entorno productivo, que depende del proveedor de nube que adopte el cliente. Es la recomendación principal de este caso de negocio. | **Abierto** |
| **R10** Rotación del equipo | El código está documentado en español, con comentarios que explican el porqué de cada decisión, 384 pruebas automatizadas que describen el comportamiento esperado y una Wiki con el contexto completo. Un relevo puede entender el sistema sin hablar con los autores. | Mitigado |

---

# 6. Viabilidad del proyecto

## 6.1 Viabilidad técnica

**El producto existe y funciona.** No es una viabilidad proyectada sino comprobada: se entregaron **33 historias de usuario y 108 story points** a lo largo de tres sprints, con **384 pruebas automatizadas** que corren sobre PostgreSQL en cada integración.

Los elementos que sustentan la viabilidad técnica:

- **El stack no tiene costo de licenciamiento** ni ataduras con un proveedor. Django, PostgreSQL y Bootstrap son estándares con comunidad amplia y documentación extensa; conseguir quien los mantenga no es un problema de mercado.
- **La calidad está automatizada, no depende de la disciplina de nadie.** Ruff verifica estilo, seguridad y el estándar de nombramiento en cada commit; `pip-audit` revisa vulnerabilidades de las dependencias; la rama principal está protegida y exige revisión de pares más el pipeline en verde para poder fusionar.
- **La configuración está separada del código.** Secretos y credenciales viven en variables de entorno, lo que permite mover el sistema entre entornos sin tocar una línea.
- **La capa analítica está desacoplada.** Los indicadores se consultan sobre vistas de solo lectura con un rol de base de datos restringido, de modo que el reporteo nunca compromete las tablas transaccionales.

**La limitación técnica conocida** es la ausencia de una política de respaldo (R9). No impide operar, pero debe resolverse antes de que el sistema sea el único registro del histórico.

## 6.2 Viabilidad operativa

**El sistema reemplaza un procedimiento que ya existe, sin pedirle a la operación que cambie su forma de trabajar.** Esa es la clave de su viabilidad operativa:

- El formulario **conserva la estructura del formato ADM-F-22** vigente desde 2021. El funcionario diligencia los mismos campos en el mismo orden; lo que cambia es que ahora el sistema impide enviarlo incompleto.
- **No exige capacitación formal.** El cliente pidió expresamente mantener el proceso «manual y fresco», sin plantillas ni precargas, y el diseño respetó esa restricción.
- **No requiere infraestructura nueva del lado del cliente.** Se accede por navegador; el correo sale por la cuenta corporativa existente.
- **Los perfiles replican los roles reales**: solicitante, analista de compras y administrador. Nadie ve ni hace más de lo que su cargo requiere.

**La condición operativa pendiente** es la adopción (R1): mientras algunos sigan enviando el Excel por correo, el sistema convive con el proceso viejo. Es un riesgo de gestión del cambio, no técnico, y se atiende con el manual de usuario y el acompañamiento inicial del área de compras.

## 6.3 Análisis costo-beneficio

| | Valor |
|---|---:|
| Inversión de pre-operación | $25.248.000 |
| Costo de operación anual | $10.440.000 |
| **Costo del primer año** | **$35.688.000** |

**El beneficio no es una proyección de ingresos**, porque VIA Compras no se vende: es una herramienta interna. El retorno está en el costo que elimina.

Los tres ahorros que el propio cliente describió:

1. **Doble digitación.** La información viajaba del solicitante al correo y del correo a la sábana, transcrita a mano. El sistema la captura una vez y la deja consultable, eliminando por completo el segundo paso.
2. **Retrabajo por formatos incompletos.** Compras no podía cotizar sin un formato bien diligenciado, y cada formato incompleto era un ciclo de ida y vuelta por correo. Ahora el sistema no deja radicar incompleto, y lo que sí hay que corregir se devuelve con observaciones dentro del mismo sistema.
3. **Errores por reutilizar formatos viejos.** El caso del equipo Fluke 725 que citó el cliente —especificaciones de un periodo que ya no correspondía— no puede repetirse con un formulario que siempre arranca en blanco.

**Lo que falta para cerrar el cálculo** es la línea base (R2): sin saber cuántos requerimientos se radican al mes ni cuánto tiempo toma la transcripción, no se puede expresar el ahorro en pesos. Los indicadores de tiempo de atención y tasa de devolución empiezan a producir ese dato desde el primer mes de operación, de modo que **el punto de equilibrio se podrá calcular con datos propios y no con supuestos**.

## 6.4 Conclusión

**El proyecto es viable y está entregado.** La viabilidad técnica no es una estimación: hay un producto funcionando, con 384 pruebas automatizadas, un pipeline de calidad que bloquea la integración de código defectuoso y una arquitectura sin costo de licenciamiento. La viabilidad operativa descansa en una decisión de diseño deliberada —conservar el formato que la operación ya conoce— que reduce la resistencia al cambio al mínimo.

La inversión del primer año, estimada en **$35.688.000**, es casi toda trabajo humano: el 71% es el desarrollo inicial y el 24% es mantenimiento. La infraestructura cuesta menos de $200.000 al mes y el costo marginal por requerimiento es despreciable, de modo que **el sistema escala en volumen sin que el costo crezca**.

Quedan dos condiciones para un despliegue productivo responsable, y conviene decirlas sin adornos:

- **Definir una política de respaldo** de la base de datos (R9). Es la única mitigación que sigue abierta y la más importante: el sistema pasa a ser el único registro del histórico de compras.
- **Obtener las cifras de la operación actual** (R2) para poder medir la mejora contra una línea base real.

Ninguna de las dos impide operar. La primera es responsabilidad compartida con el área de tecnología de Coinogas; la segunda se resuelve sola en el primer mes de uso, porque el sistema ya mide lo necesario para producirla.

---

_Secciones 1 a 3 en [[Caso-de-Negocio-V2]] · Riesgos y mitigaciones operativas en [[Acuerdos-con-el-Cliente]]_
