# Estrategia de Pruebas Automáticas — Sprint 2

Cada funcionalidad entregada tiene al menos **dos pruebas automáticas**: una de
*happy path* y otra de *flujo alternativo*. Las pruebas corren en el CI (GitHub
Actions) en cada PR, y un merge se bloquea si fallan.

## Tabla de estrategia

| Funcionalidad | Tipo de prueba | Justificación |
|---|---|---|
| HU-16 Consecutivo único | Unitaria + Concurrencia | El formato es regla pura (unitaria); la unicidad bajo concurrencia exige hilos con `SELECT FOR UPDATE` real. |
| HU-15 Validación obligatoria | Integración (vista) | La regla vive en el borde HTTP; probar la vista garantiza que aplica aun sin el navegador. |
| HU-06/07 Ítems | Integración (formset) | El formset y la transacción encabezado+ítems se prueban juntos: "todo o nada". |
| HU-19 Notificación correo | Integración con mock SMTP | Verifica que el correo se dispara sin enviar correo real. |
| HU-34 Aviso antes de enviar | Escenario (plantilla) | Happy: el modal y su resumen están en el HTML. Alt: envío inválido no radica; borrador omite el aviso. |
| HU-29 Vistas analíticas | Integración (SQL) | Happy: las vistas desnormalizan y agregan bien. Alt: requerimiento sin ítems reporta 0; la vista es de solo lectura. |
| HU-22 Ficha completa | Integración + permisos | Happy: el analista ve todo el detalle. Alt: solicitante 403, consecutivo inexistente 404. |

## Happy path + alternativo por HU del Sprint 2

- HU-34 — happy: modal presente / alt: envío inválido no radica
- HU-29 — happy: vista desnormaliza y agrega / alt: sin ítems reporta 0; solo lectura
- HU-22 — happy: ficha completa / alt: 403 a solicitante y 404 a consecutivo inexistente

## Extras del Sprint 2

- [x] Corregir hallazgos de análisis estático del Sprint 1 → Ruff pasa limpio.
- [x] Correr pruebas en cada PR → configurado en `ci.yml` (jobs calidad, seguridad, pruebas).
- [ ] Bloquear merge si fallan → con la protección de rama de `main`.
- [ ] Control de coverage → agregar `coverage` al pipeline (tarea de Villada).

### Propuesta para coverage en el CI

En `requirements-dev.txt`: agregar `coverage`. En `ci.yml`, reemplazar el paso de pruebas por:

    coverage run manage.py test --verbosity 2
    coverage report --fail-under=80
    coverage xml
