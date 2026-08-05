# VIA Coinogas

**Sistema de radicación digital de requerimientos de compra**

Proyecto Integrador 2 · Universidad EAFIT · Ingeniería de Sistemas

---

## De qué se trata

Coinogas radica hoy sus requerimientos de compra diligenciando a mano el formato **ADM-F-22 «Manifestación Requerimiento de Compra»** en Excel y enviándolo por correo. El área de compras vuelve a transcribir esa información a un archivo consolidado que internamente llaman *la sábana*.

Ese proceso no deja trazabilidad, arrastra errores cuando alguien reutiliza un formato antiguo, y obliga a digitar dos veces la misma información.

**VIA Coinogas** reemplaza ese archivo por un formulario web conectado a una base de datos central, con validación de campos obligatorios, adjunto de fotografías y una bandeja centralizada para el área de compras. Sobre esa base se expone además una capa analítica de solo lectura que alimenta un tablero de indicadores en Power BI.

---

## Equipo

| Integrante | Rol |
|---|---|
| David Cuadros | Product Owner · enlace con el cliente · tablero de indicadores |
| Juan Esteban Villada | Scrum Master · desarrollador backend |
| Juan Camilo Gómez | Desarrollador backend · persistencia y capa analítica |
| Juan Pablo Posso | Desarrollador frontend · calidad y pruebas |

**Cliente:** Coinogas. Interlocutor principal: Sergio Andrés Quintero Albarracín.

---

## Entregables del Sprint 0

| Entregable | Peso | Estado |
|---|---|---|
| Repositorios, Wiki, acuerdos y evidencias | 10 | En curso |
| [Definición del Producto](1-Generalidades-del-Proyecto) | 20 | Completo |
| Diseño de la Arquitectura | 30 | En curso |
| Mockups de las interfaces | 20 | En curso |
| Presentación | 20 | En curso |

---

## Índice de la Wiki

**Definición del Producto**
- [Sección 1 · Generalidades del Proyecto](1-Generalidades-del-Proyecto)
- [Sección 2 · Determinación de Necesidades](2-Determinacion-de-Necesidades)
- [Sección 3 · Story Mapping y Backlog](3-Story-Mapping-y-Backlog)

**Gestión del proyecto**
- [Acuerdos con el cliente](Acuerdos-con-el-Cliente)
- [Evidencias de las ceremonias](Evidencias-de-Ceremonias)
- [Glosario de términos](Glosario)

---

## Stack técnico

| Capa | Tecnología |
|---|---|
| Backend | Django 5 (Python) |
| Base de datos | PostgreSQL |
| Frontend | Plantillas de Django + Bootstrap 5 |
| Imágenes | Pillow |
| Analítica | Vistas SQL de solo lectura + Microsoft Power BI |
| Despliegue | Docker |
| Control de versiones | Git + GitHub |
| Gestión del proyecto | GitHub Issues, Milestones y Projects |
