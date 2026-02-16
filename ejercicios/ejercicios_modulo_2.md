# Ejercicios - Módulo 2: Administración del Sistema

## Ejercicio 2.1: Gestión de Usuarios y Grupos

**Objetivo:** Administrar usuarios y grupos del sistema.

1. Crea tres usuarios: `alumno1`, `alumno2` y `profesor`.
2. Crea un grupo llamado `curso_linux`.
3. Agrega los tres usuarios al grupo `curso_linux`.
4. Verifica la membresía con `groups alumno1`.
5. Crea un directorio `/opt/curso_compartido` y asígnalo al grupo `curso_linux`.
6. Establece permisos para que solo los miembros del grupo puedan leer y escribir:
   ```bash
   sudo chmod 770 /opt/curso_compartido
   sudo chown :curso_linux /opt/curso_compartido
   ```
7. Inicia sesión como `alumno1` (`su - alumno1`) y verifica que puedes crear archivos en el directorio compartido.
8. Elimina `alumno2` y su directorio home.

---

## Ejercicio 2.2: Gestión de Procesos

**Objetivo:** Monitorizar y controlar procesos del sistema.

1. Abre `top` y observa:
   - ¿Qué proceso consume más CPU?
   - ¿Cuánta memoria RAM está en uso?
   - ¿Cuántos procesos están corriendo en total?
2. Ejecuta `sleep 300 &` para lanzar un proceso en segundo plano.
3. Encuéntralo con `ps aux | grep sleep`.
4. Anota su PID y termínalo con `kill PID`.
5. Lanza tres procesos `sleep` en segundo plano.
6. Lista los trabajos con `jobs`.
7. Trae uno al frente con `fg %2` y luego suspéndelo con `Ctrl+Z`.
8. Reanúdalo en segundo plano con `bg`.

---

## Ejercicio 2.3: Gestión de Paquetes

**Objetivo:** Instalar, buscar y eliminar software.

1. Actualiza la lista de paquetes disponibles.
2. Busca el paquete `htop` y verifica si está instalado.
3. Instala `htop` y `tree`.
4. Ejecuta ambos para verificar que funcionan.
5. Muestra información detallada del paquete `htop` (versión, descripción, dependencias).
6. Desinstala `tree` completamente (incluyendo archivos de configuración).
7. Limpia los paquetes descargados del caché.

---

## Ejercicio 2.4: Servicios y Systemd

**Objetivo:** Gestionar servicios del sistema con systemd.

1. Lista todos los servicios activos:
   ```bash
   systemctl list-units --type=service --state=active
   ```
2. Verifica el estado del servicio SSH (`sshd`). Si no está instalado, instálalo.
3. Detén el servicio SSH y verifica su estado.
4. Inicia el servicio SSH de nuevo.
5. Deshabilita SSH del arranque automático. Luego habilítalo de nuevo.
6. Consulta los logs del servicio SSH con `journalctl -u sshd -n 20`.
7. Investiga: ¿qué diferencia hay entre `systemctl stop` y `systemctl disable`?

---

[Volver al README](../README.md)
