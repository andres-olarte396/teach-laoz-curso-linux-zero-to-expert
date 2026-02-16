# Ejercicios - Módulo 5: Temas Avanzados y Experto

## Ejercicio 5.1: Gestión de Discos

**Objetivo:** Particionar, formatear y montar sistemas de archivos.

> Nota: Usa discos virtuales para practicar sin riesgo. En VirtualBox, agrega un disco duro virtual adicional.

1. Identifica los discos disponibles con `lsblk`.
2. Crea dos particiones en el disco nuevo con `fdisk`:
   - Partición 1: 500MB
   - Partición 2: resto del espacio
3. Formatea la primera partición como `ext4` y la segunda como `xfs`.
4. Crea puntos de montaje:
   ```bash
   sudo mkdir -p /mnt/datos /mnt/backups
   ```
5. Monta las particiones en los puntos creados.
6. Verifica el montaje con `df -h` y `mount | grep /mnt`.
7. Agrega las entradas en `/etc/fstab` para montaje automático al arranque.
8. Prueba el fstab sin reiniciar: `sudo mount -a`.

---

## Ejercicio 5.2: Logs y Monitoreo

**Objetivo:** Analizar logs del sistema para diagnóstico.

1. Examina los últimos 50 registros del journal del sistema:
   ```bash
   journalctl -n 50
   ```
2. Filtra los logs de la última hora: `journalctl --since "1 hour ago"`.
3. Busca todos los intentos de inicio de sesión fallidos:
   ```bash
   journalctl -u sshd | grep "Failed"
   ```
4. Analiza el log de arranque: `journalctl -b`.
5. Crea un script `analizar_logs.sh` que:
   - Cuente los errores en los logs del último día.
   - Identifique los 5 servicios con más mensajes.
   - Genere un resumen en un archivo `reporte_logs.txt`.
6. Configura la rotación de un log personalizado editando `/etc/logrotate.d/`.

---

## Ejercicio 5.3: Compilación desde Código Fuente

**Objetivo:** Compilar e instalar software desde el código fuente.

1. Instala las herramientas de compilación:
   ```bash
   sudo apt install build-essential
   ```
2. Descarga el código fuente de un programa simple (por ejemplo, `htop` o `tree` desde su repositorio).
3. Extrae el archivo, entra en el directorio y sigue el proceso clásico:
   ```bash
   ./configure
   make
   sudo make install
   ```
4. Verifica que el programa funciona.
5. Investiga los módulos del kernel cargados:
   ```bash
   lsmod
   modinfo nombre_modulo
   ```
6. ¿Qué módulo gestiona tu tarjeta de red? Encuéntralo con `lspci -k`.

---

## Ejercicio 5.4: Seguridad y Hardening

**Objetivo:** Aplicar prácticas de seguridad en un servidor.

### Ejercicio A: Auditoría básica
1. Revisa los usuarios del sistema:
   ```bash
   cat /etc/passwd | grep -v nologin | grep -v false
   ```
2. Identifica usuarios con UID 0 (permisos de root): `awk -F: '$3 == 0 {print $1}' /etc/passwd`.
3. Busca archivos con el bit SUID activo:
   ```bash
   find / -perm -4000 -type f 2>/dev/null
   ```
4. Verifica puertos abiertos: `ss -tulnp`.

### Ejercicio B: Hardening SSH
1. Edita `/etc/ssh/sshd_config` y aplica:
   - Deshabilita el login de root: `PermitRootLogin no`
   - Cambia el puerto por defecto: `Port 2222`
   - Deshabilita autenticación por contraseña (si ya tienes claves): `PasswordAuthentication no`
2. Reinicia SSH y verifica que los cambios funcionan.

### Ejercicio C: Fail2Ban
1. Instala Fail2Ban: `sudo apt install fail2ban`.
2. Crea una configuración local: `sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local`.
3. Configura protección para SSH con un máximo de 3 intentos y ban de 10 minutos.
4. Inicia el servicio y verifica su estado.
5. Revisa los bans activos: `sudo fail2ban-client status sshd`.

---

## Ejercicio 5.5: Virtualización y Contenedores

**Objetivo:** Trabajar con Docker para crear y gestionar contenedores.

1. Instala Docker siguiendo la documentación oficial.
2. Verifica la instalación: `docker --version` y `docker run hello-world`.
3. Ejecuta un contenedor Ubuntu interactivo:
   ```bash
   docker run -it ubuntu:22.04 bash
   ```
4. Dentro del contenedor, instala `curl` y verifica que funciona. Luego sal con `exit`.
5. Crea un `Dockerfile` para una aplicación web simple:
   ```dockerfile
   FROM nginx:alpine
   COPY index.html /usr/share/nginx/html/
   EXPOSE 80
   ```
6. Crea un `index.html` con contenido personalizado.
7. Construye la imagen: `docker build -t mi-web:v1 .`
8. Ejecuta el contenedor mapeando el puerto:
   ```bash
   docker run -d -p 8080:80 mi-web:v1
   ```
9. Abre `http://localhost:8080` en tu navegador para verificar.
10. Lista los contenedores activos, detenlo y elimínalo.

---

[Volver al README](../README.md)
