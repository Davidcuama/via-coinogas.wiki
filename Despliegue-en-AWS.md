# Despliegue en AWS

VIA Compras está desplegada en una nube pública y disponible para el cliente en:

> ## **https://100-59-66-253.sslip.io**

El acceso requiere una cuenta. Las del cliente (Gerardo Cuadros, Sergio Quintero y Alejandra Silva) ya están creadas y sus contraseñas se entregaron por un canal privado. Las demás las crea el administrador del sistema desde el panel `/admin`.

Esta página cuenta **cómo quedó montado el servidor y por qué**. La guía para repetirlo paso a paso desde cero está en el repositorio, en [`despliegue/README.md`](https://github.com/Davidcuama/via-coinogas/blob/main/despliegue/README.md), junto con los archivos de configuración que se usaron.

---

## 1. Arquitectura

```
Navegador ──HTTPS──▶ nginx ──socket──▶ gunicorn ──▶ Django ──▶ PostgreSQL
                       │                               │
                  certificado                     adjuntos en disco
                 (Let's Encrypt)               (/srv/via-compras/media)
```

| Pieza | Qué hace |
|---|---|
| **nginx** | Recibe el tráfico de internet, termina el HTTPS y le pasa cada petición a la aplicación. Rechaza archivos de más de 105 MB antes de que lleguen a Django. |
| **gunicorn** | Corre la aplicación Django con 3 procesos. Lo mantiene vivo **systemd**: arranca solo cuando el servidor se reinicia y se levanta otra vez si se cae. |
| **Django + WhiteNoise** | La aplicación. WhiteNoise entrega el CSS, el logo y los scripts ya comprimidos. |
| **PostgreSQL 16** | La base de datos, en la misma máquina. Solo escucha conexiones locales: no está expuesta a internet. |
| **cron** | Corre las dos tareas programadas: el respaldo diario y la actualización del tablero. |

## 2. El servidor

| | |
|---|---|
| Proveedor | Amazon Web Services · EC2 |
| Tipo de instancia | `t3.micro`: 2 vCPU, 1 GB de RAM, más 1 GB de memoria de intercambio |
| Sistema operativo | Ubuntu Server 24.04 LTS |
| Disco | 20 GB (gp3) |
| Dirección | IP elástica `100.59.66.253`: no cambia si la instancia se reinicia |
| Dominio | `100-59-66-253.sslip.io` |
| Certificado | Let's Encrypt, con renovación automática |
| Zona horaria | America/Bogota |
| Fecha del despliegue | 4 de noviembre de 2026 |

**Puertos abiertos (grupo de seguridad):** 80 y 443 para todo el mundo, porque es un sitio web. El 22 (SSH) solo para la IP del administrador y para el servicio *EC2 Instance Connect* de AWS, que permite abrir una terminal desde la consola web. La base de datos no tiene puerto abierto.

---

## 3. Decisiones

**EC2 y no App Runner.** App Runner es más cómodo, porque se le da el repositorio y despliega solo, pero su disco se borra en cada redespliegue. Los adjuntos de HU-11 (fotos y fichas técnicas) se guardan en disco, así que con App Runner se perderían en la primera actualización. En EC2 el disco persiste.

**Un dominio de sslip.io en vez de la IP sola.** Let's Encrypt emite certificados para nombres de dominio, y sin certificado el navegador marca el sitio como «No seguro» y las contraseñas viajan sin cifrar. `sslip.io` es un servicio gratuito que convierte una IP en un nombre (`100-59-66-253.sslip.io` → `100.59.66.253`), y con ese nombre Let's Encrypt sí emite el certificado. Si Coinogas crea un subdominio propio, por ejemplo `compras.coinogas.com`, el cambio en el servidor toma unos cinco minutos: se cambia el nombre en el `.env` y en nginx y se vuelve a pedir el certificado.

**La aplicación solo responde a su nombre.** Entrar por `http://100.59.66.253` da *400 Bad Request*. Es a propósito: Django rechaza las peticiones que no llegan con el nombre autorizado (`ALLOWED_HOSTS`).

**Los adjuntos no los sirve nginx.** Lo habitual es que nginx entregue los archivos subidos directamente. Aquí no: pasan por una vista de Django que revisa que quien los pide sea el dueño del requerimiento o el área de compras. Con una ruta directa, cualquiera con sesión podría recorrer las fotos de todos adivinando la dirección.

**Los secretos no están en el repositorio.** La clave secreta de Django y la contraseña de la base se generaron al azar dentro del servidor y se escribieron directo en `/srv/via-compras/.env`, que solo puede leer el usuario de la aplicación (permisos `600`). Nadie las tecleó ni pasaron por un chat.

**Un usuario propio para la aplicación.** La aplicación corre con el usuario `via`, sin privilegios de administrador. El único permiso de `sudo` que tiene es reiniciar su propio servicio, que es lo que necesita el script de actualización.

---

## 4. Configuración de producción

Lo que cambia frente a desarrollo se controla con variables del `.env`, documentadas en [`.env.example`](https://github.com/Davidcuama/via-coinogas/blob/main/.env.example):

| Variable | En producción | Para qué |
|---|---|---|
| `DEBUG` | `False` | Que un error no le muestre al visitante el código ni la configuración. |
| `ALLOWED_HOSTS` | `100-59-66-253.sslip.io` | Solo se atiende el nombre propio. |
| `USAR_HTTPS` | `True` | Fuerza HTTPS, marca las cookies como seguras y activa HSTS. |
| `CSRF_TRUSTED_ORIGINS` | `https://100-59-66-253.sslip.io` | Sin esto, detrás de nginx todos los formularios, incluido el de ingreso, fallarían con 403. |
| `DB_*` | Rol `via_app`, base `via_coinogas` | Un rol propio, no el superusuario de PostgreSQL. |
| `EMAIL_HOST` | *vacío por ahora* | Ver la sección 8. |

El chequeo de seguridad de Django (`manage.py check --deploy`) pasa sin avisos con esta configuración, y lo verifica una prueba automática en cada *pull request* (`ConfiguracionProduccionTests`). Así, si alguien rompe la configuración de producción, el CI lo detecta antes de que llegue al servidor.

---

## 5. Tareas programadas

| Hora | Tarea | Registro |
|---|---|---|
| 2:30 a. m. | **Respaldo de la base de datos** (`respaldar.sh`). Conserva los últimos 10. | `registros/respaldo.log` |
| 6:00 a. m. | **Actualización de los datos del tablero de Power BI** (HU-33). | `registros/tablero.log` |

El respaldo atiende el riesgo **R9 · Pérdida de datos**. El primero se hizo a mano al terminar el despliegue (`via-20261104-011853-manual.dump`) para comprobar que funciona. Hoy los respaldos quedan en el mismo servidor, así que protegen contra un error humano o una actualización fallida, pero no contra la pérdida de la máquina. Ver la sección 8.

---

## 6. Actualizar a una versión nueva

Cuando se fusiona algo a `main`, en el servidor se corre un solo comando:

```bash
sudo -iu via /srv/via-compras/despliegue/actualizar.sh
```

El script hace, en orden: trae el código, instala dependencias, verifica la configuración, **respalda la base**, aplica migraciones, reúne estáticos y reinicia. **Si cualquier paso falla, vuelve el código a la versión que estaba corriendo** y se detiene, de modo que una actualización rota no deja el sitio caído.

---

## 7. Operación

| Para… | Comando |
|---|---|
| Ver si está arriba | `systemctl status via-compras` |
| Ver los registros en vivo | `journalctl -u via-compras -f` |
| Errores de nginx | `sudo tail -f /var/log/nginx/error.log` |
| Respaldar ya | `sudo -iu via /srv/via-compras/despliegue/respaldar.sh manual` |
| Actualizar el tablero ya | `sudo -iu via bash -c 'cd /srv/via-compras && .venv/bin/python manage.py actualizar_tablero'` |
| Cambiar la contraseña de una cuenta | `sudo -iu via bash -c 'cd /srv/via-compras && .venv/bin/python manage.py changepassword <usuario>'` |
| Probar la renovación del certificado | `sudo certbot renew --dry-run` |

---

## 8. Pendiente y limitaciones conocidas

| Tema | Estado | Qué falta |
|---|---|---|
| **Correo corporativo** | Pendiente del cliente | Coinogas debe entregar el servidor SMTP y una cuenta de envío. Mientras tanto, los avisos al área de compras y al solicitante se escriben en el registro del servidor en vez de enviarse. **La radicación funciona igual**: el diseño ya contemplaba que el correo nunca tumbe una radicación. |
| **Áreas y centros de costo reales** | Pendiente del cliente | Se cargan desde `/admin` cuando Coinogas entregue el listado. Sin ellos no se puede radicar. |
| **Copia de respaldos fuera del servidor** | Recomendado | Copiar los respaldos diarios a otro lugar, por ejemplo un bucket de S3, para que sobrevivan a la pérdida de la instancia. También hay que probar una restauración completa. |
| **Capacidad** | Suficiente para la validación | `t3.micro` alcanza para el volumen estimado (5–15 usuarios a la vez). Si en operación real se queda corta, se cambia a `t3.small` desde la consola de AWS en minutos, sin reinstalar nada. |
| **Dominio propio** | Opcional | Ver la sección 3. |

---

_Guía técnica: [`despliegue/README.md`](https://github.com/Davidcuama/via-coinogas/blob/main/despliegue/README.md) · [[Tablero-de-Indicadores]] · [[Informe-de-Cierre]] · [[Pitch-Sprint-3]]_
