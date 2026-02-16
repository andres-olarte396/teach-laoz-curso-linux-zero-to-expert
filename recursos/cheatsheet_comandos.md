# Cheat Sheet de Comandos Linux

Referencia rápida de los comandos más usados organizados por categoría.

---

## Navegación y Sistema de Archivos

| Comando  | Descripción                       | Ejemplo                  |
| -------- | --------------------------------- | ------------------------ |
| `pwd`    | Muestra el directorio actual      | `pwd`                    |
| `ls`     | Lista archivos y directorios      | `ls -lah`                |
| `cd`     | Cambia de directorio              | `cd /var/log`            |
| `mkdir`  | Crea directorios                  | `mkdir -p ruta/nueva`    |
| `touch`  | Crea archivo vacío                | `touch archivo.txt`      |
| `cp`     | Copia archivos/directorios        | `cp -r origen destino`   |
| `mv`     | Mueve o renombra                  | `mv viejo.txt nuevo.txt` |
| `rm`     | Elimina archivos/directorios      | `rm -r carpeta`          |
| `find`   | Busca archivos                    | `find / -name "*.log"`   |
| `locate` | Busca archivos (base de datos)    | `locate archivo.conf`    |
| `tree`   | Muestra estructura de directorios | `tree -L 2`              |

## Visualización de Archivos

| Comando | Descripción                    | Ejemplo                     |
| ------- | ------------------------------ | --------------------------- |
| `cat`   | Muestra contenido completo     | `cat archivo.txt`           |
| `less`  | Muestra con paginación         | `less archivo.log`          |
| `head`  | Muestra primeras líneas        | `head -n 20 archivo.txt`    |
| `tail`  | Muestra últimas líneas         | `tail -f /var/log/syslog`   |
| `grep`  | Busca patrones en texto        | `grep -r "error" /var/log/` |
| `wc`    | Cuenta líneas, palabras, bytes | `wc -l archivo.txt`         |
| `diff`  | Compara dos archivos           | `diff archivo1 archivo2`    |

## Editores de Texto

| Acción          | Nano                | Vim               |
| --------------- | ------------------- | ----------------- |
| Abrir archivo   | `nano archivo.txt`  | `vim archivo.txt` |
| Guardar         | `Ctrl+O`            | `:w`              |
| Salir           | `Ctrl+X`            | `:q`              |
| Guardar y salir | `Ctrl+O` + `Ctrl+X` | `:wq` o `ZZ`      |
| Buscar          | `Ctrl+W`            | `/texto`          |

## Permisos y Propiedad

| Comando | Descripción                 | Ejemplo                       |
| ------- | --------------------------- | ----------------------------- |
| `chmod` | Cambia permisos             | `chmod 755 script.sh`         |
| `chown` | Cambia propietario          | `chown usuario:grupo archivo` |
| `umask` | Define permisos por defecto | `umask 022`                   |

**Permisos numéricos:** `r=4`, `w=2`, `x=1`

| Número | Permiso | Significado                     |
| ------ | ------- | ------------------------------- |
| `7`    | `rwx`   | Lectura + Escritura + Ejecución |
| `6`    | `rw-`   | Lectura + Escritura             |
| `5`    | `r-x`   | Lectura + Ejecución             |
| `4`    | `r--`   | Solo lectura                    |
| `0`    | `---`   | Sin permisos                    |

## Usuarios y Grupos

| Comando    | Descripción               | Ejemplo                         |
| ---------- | ------------------------- | ------------------------------- |
| `whoami`   | Muestra usuario actual    | `whoami`                        |
| `id`       | Muestra UID, GID y grupos | `id usuario`                    |
| `useradd`  | Crea usuario              | `sudo useradd -m nuevo`         |
| `passwd`   | Cambia contraseña         | `sudo passwd usuario`           |
| `usermod`  | Modifica usuario          | `sudo usermod -aG sudo usuario` |
| `userdel`  | Elimina usuario           | `sudo userdel -r usuario`       |
| `groupadd` | Crea grupo                | `sudo groupadd devs`            |
| `su`       | Cambia de usuario         | `su - otro_usuario`             |
| `sudo`     | Ejecuta como root         | `sudo apt update`               |

## Procesos

| Comando        | Descripción                           | Ejemplo               |
| -------------- | ------------------------------------- | --------------------- |
| `ps`           | Lista procesos                        | `ps aux`              |
| `top` / `htop` | Monitor interactivo                   | `top`                 |
| `kill`         | Termina un proceso                    | `kill -9 PID`         |
| `killall`      | Termina procesos por nombre           | `killall firefox`     |
| `bg`           | Envía proceso al fondo                | `bg %1`               |
| `fg`           | Trae proceso al frente                | `fg %1`               |
| `jobs`         | Lista procesos en segundo plano       | `jobs`                |
| `nohup`        | Ejecuta sin colgar al cerrar terminal | `nohup ./script.sh &` |

## Gestión de Paquetes

| Acción           | Debian/Ubuntu (apt)        | Red Hat/Fedora (dnf)       |
| ---------------- | -------------------------- | -------------------------- |
| Actualizar repos | `sudo apt update`          | `sudo dnf check-update`    |
| Instalar paquete | `sudo apt install paquete` | `sudo dnf install paquete` |
| Eliminar paquete | `sudo apt remove paquete`  | `sudo dnf remove paquete`  |
| Actualizar todo  | `sudo apt upgrade`         | `sudo dnf upgrade`         |
| Buscar paquete   | `apt search nombre`        | `dnf search nombre`        |

## Servicios (Systemd)

| Comando                      | Descripción                 |
| ---------------------------- | --------------------------- |
| `systemctl start servicio`   | Inicia un servicio          |
| `systemctl stop servicio`    | Detiene un servicio         |
| `systemctl restart servicio` | Reinicia un servicio        |
| `systemctl status servicio`  | Muestra estado del servicio |
| `systemctl enable servicio`  | Habilita al arranque        |
| `systemctl disable servicio` | Deshabilita al arranque     |
| `journalctl -u servicio`     | Ver logs de un servicio     |

## Redes

| Comando            | Descripción                | Ejemplo                           |
| ------------------ | -------------------------- | --------------------------------- |
| `ip a`             | Muestra interfaces de red  | `ip a`                            |
| `ping`             | Prueba conectividad        | `ping -c 4 google.com`            |
| `traceroute`       | Traza la ruta a un host    | `traceroute google.com`           |
| `netstat` / `ss`   | Muestra conexiones activas | `ss -tulnp`                       |
| `curl`             | Realiza peticiones HTTP    | `curl -I https://example.com`     |
| `wget`             | Descarga archivos          | `wget https://url/archivo.tar.gz` |
| `dig` / `nslookup` | Consulta DNS               | `dig google.com`                  |

## SSH

| Comando                            | Descripción                     |
| ---------------------------------- | ------------------------------- |
| `ssh usuario@host`                 | Conecta a servidor remoto       |
| `ssh-keygen`                       | Genera par de claves SSH        |
| `ssh-copy-id usuario@host`         | Copia clave pública al servidor |
| `scp archivo usuario@host:/ruta`   | Copia archivo al servidor       |
| `scp usuario@host:/ruta/archivo .` | Descarga archivo del servidor   |

## Firewall (UFW)

| Comando                  | Descripción                  |
| ------------------------ | ---------------------------- |
| `sudo ufw status`        | Muestra estado del firewall  |
| `sudo ufw enable`        | Activa el firewall           |
| `sudo ufw allow 22`      | Permite puerto 22 (SSH)      |
| `sudo ufw deny 80`       | Bloquea puerto 80            |
| `sudo ufw allow from IP` | Permite tráfico desde una IP |

## Redirecciones y Tuberías

| Operador | Descripción                              | Ejemplo                     |
| -------- | ---------------------------------------- | --------------------------- |
| `>`      | Redirige stdout a archivo (sobreescribe) | `echo "hola" > archivo.txt` |
| `>>`     | Redirige stdout a archivo (añade)        | `echo "más" >> archivo.txt` |
| `2>`     | Redirige stderr a archivo                | `cmd 2> errores.log`        |
| `&>`     | Redirige stdout y stderr                 | `cmd &> todo.log`           |
| `<`      | Usa archivo como stdin                   | `sort < lista.txt`          |
| `\|`     | Pipe: salida de uno → entrada de otro    | `cat log \| grep error`     |

## Discos y Almacenamiento

| Comando  | Descripción                     | Ejemplo                     |
| -------- | ------------------------------- | --------------------------- |
| `df`     | Espacio en disco por partición  | `df -h`                     |
| `du`     | Espacio usado por archivos      | `du -sh /home/`             |
| `lsblk`  | Lista dispositivos de bloque    | `lsblk`                     |
| `fdisk`  | Gestión de particiones          | `sudo fdisk /dev/sdb`       |
| `mount`  | Monta un sistema de archivos    | `sudo mount /dev/sdb1 /mnt` |
| `umount` | Desmonta un sistema de archivos | `sudo umount /mnt`          |

## Compresión y Archivado

| Comando    | Descripción             | Ejemplo                         |
| ---------- | ----------------------- | ------------------------------- |
| `tar -czf` | Crear archivo .tar.gz   | `tar -czf backup.tar.gz /datos` |
| `tar -xzf` | Extraer archivo .tar.gz | `tar -xzf backup.tar.gz`        |
| `zip`      | Comprimir en .zip       | `zip -r archivo.zip carpeta/`   |
| `unzip`    | Descomprimir .zip       | `unzip archivo.zip`             |

## Docker (Básico)

| Comando                      | Descripción                       |
| ---------------------------- | --------------------------------- |
| `docker run -it imagen bash` | Ejecuta contenedor interactivo    |
| `docker ps`                  | Lista contenedores activos        |
| `docker ps -a`               | Lista todos los contenedores      |
| `docker images`              | Lista imágenes descargadas        |
| `docker pull imagen`         | Descarga una imagen               |
| `docker build -t nombre .`   | Construye imagen desde Dockerfile |
| `docker stop contenedor`     | Detiene un contenedor             |
| `docker rm contenedor`       | Elimina un contenedor             |

## Atajos de Teclado en Terminal

| Atajo     | Acción                                |
| --------- | ------------------------------------- |
| `Ctrl+C`  | Cancela el comando actual             |
| `Ctrl+Z`  | Suspende el proceso actual            |
| `Ctrl+D`  | Cierra la terminal / EOF              |
| `Ctrl+L`  | Limpia la pantalla                    |
| `Ctrl+R`  | Busca en el historial de comandos     |
| `Ctrl+A`  | Mueve cursor al inicio de la línea    |
| `Ctrl+E`  | Mueve cursor al final de la línea     |
| `Tab`     | Autocompletado de comandos y rutas    |
| `Tab Tab` | Muestra todas las opciones posibles   |
| `!!`      | Repite el último comando              |
| `!$`      | Último argumento del comando anterior |

---

[Volver al inicio](../README.md)
