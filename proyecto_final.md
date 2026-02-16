# Proyecto Final Integrador: Servidor Web en Producción

## Descripción

En este proyecto final pondrás en práctica todos los conocimientos adquiridos durante el curso. Configurarás un servidor Linux desde cero, lo asegurarás, desplegarás una aplicación web y automatizarás su mantenimiento.

**Duración estimada:** 6-10 horas

---

## Objetivo

Configurar un servidor Linux completo que hospede una aplicación web con:
- Gestión correcta de usuarios y permisos
- Conectividad de red segura
- Firewall configurado
- Monitoreo automatizado
- Backups automáticos

---

## Requisitos Previos

- Haber completado todos los módulos del curso (0-5).
- Una máquina virtual limpia con Ubuntu Server 22.04 LTS instalado.

---

## Fases del Proyecto

### Fase 1: Preparación del Servidor

1. Actualiza el sistema completamente.
2. Configura el hostname como `servidor-web-linux`.
3. Configura la zona horaria correcta.
4. Crea los siguientes usuarios y grupos:
   | Usuario | Grupo Principal | Grupos Adicionales | Propósito |
   |---------|-----------------|-------------------|-----------|
   | `admin` | `admin` | `sudo` | Administración |
   | `deploy` | `deploy` | `www-data` | Despliegue |
   | `monitor` | `monitor` | — | Monitoreo (solo lectura) |
5. Deshabilita el acceso directo como `root`.

### Fase 2: Seguridad y Acceso Remoto

1. Genera claves SSH en tu máquina local y configúralas para `admin` y `deploy`.
2. Modifica la configuración SSH:
   - Puerto personalizado (ej: 2222)
   - Deshabilitar login por contraseña
   - Deshabilitar login de root
   - Permitir solo a los usuarios `admin` y `deploy`
3. Configura UFW:
   - Permite SSH en el puerto personalizado
   - Permite HTTP (80) y HTTPS (443)
   - Deniega todo lo demás
4. Instala y configura Fail2Ban para SSH.

### Fase 3: Despliegue de la Aplicación

1. Instala Nginx como servidor web.
2. Crea una estructura de directorios para el sitio:
   ```
   /var/www/mi-sitio/
   ├── index.html
   ├── css/
   │   └── estilo.css
   └── img/
   ```
3. Crea una página HTML sencilla que muestre:
   - Título: "Proyecto Final - Curso Linux"
   - Tu nombre
   - Lista de los módulos que completaste
   - Información del servidor (generada dinámicamente por un script CGI o SSI)
4. Configura un virtual host en Nginx para servir el sitio.
5. Ajusta permisos: el usuario `deploy` debe poder actualizar los archivos.
6. Verifica que el sitio es accesible desde el navegador.

### Fase 4: Monitoreo y Logs

1. Crea un script `monitor_servidor.sh` que registre cada hora:
   - Uso de CPU y memoria
   - Espacio en disco
   - Número de conexiones activas al servidor web
   - Estado del servicio Nginx
2. Configura el script en cron para el usuario `monitor`.
3. Configura logrotate para los logs de tu aplicación.
4. Crea un script `alerta.sh` que:
   - Verifique que Nginx está corriendo
   - Si está caído, intente reiniciarlo
   - Registre el evento en `/var/log/alertas.log`
5. Programa `alerta.sh` para que se ejecute cada 5 minutos.

### Fase 5: Backup y Recuperación

1. Crea un script `backup_sitio.sh` que:
   - Comprima `/var/www/mi-sitio/` en un archivo `.tar.gz` con fecha.
   - Comprima la configuración de Nginx.
   - Guarde los backups en `/opt/backups/`.
   - Elimine backups con más de 7 días de antigüedad.
2. Programa el backup para que se ejecute diariamente a las 2:00 AM.
3. Prueba la restauración: elimina el sitio y restáuralo desde el backup.

---

## Entregables

Al finalizar, deberás tener:

- [ ] Servidor actualizado con hostname configurado
- [ ] Usuarios y grupos creados con permisos correctos
- [ ] SSH configurado con claves y hardening aplicado
- [ ] Firewall UFW activo con reglas apropiadas
- [ ] Fail2Ban protegiendo SSH
- [ ] Nginx sirviendo la página web correctamente
- [ ] Script de monitoreo ejecutándose cada hora
- [ ] Script de alerta verificando Nginx cada 5 minutos
- [ ] Backup automatizado diario con limpieza de antiguos
- [ ] Toda la configuración documentada en un archivo `DOCUMENTACION.md`

---

## Criterios de Evaluación

| Criterio | Puntos |
|----------|--------|
| Configuración del servidor y usuarios | 15 |
| Seguridad SSH y firewall | 20 |
| Despliegue del sitio web funcional | 20 |
| Scripts de monitoreo y alertas | 20 |
| Sistema de backup y recuperación | 15 |
| Documentación | 10 |
| **Total** | **100** |

---

## Bonus (Opcional)

- Despliega la aplicación usando Docker en lugar de Nginx nativo.
- Configura un segundo servidor como réplica de backups mediante SCP automatizado.
- Implementa monitoreo con herramientas como `nmon` o crea un dashboard en HTML que muestre el estado.
- Configura SELinux o AppArmor con políticas personalizadas.

---

[Volver al inicio](README.md)
