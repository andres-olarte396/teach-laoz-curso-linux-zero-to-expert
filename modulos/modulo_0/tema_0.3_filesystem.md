# Tema 0.3: Estructura del Sistema de Archivos

## Introducción

En Windows, estamos acostumbrados a ver unidades de disco como `C:`, `D:`, etc. En Linux, **no existen las letras de unidad**. Todo el sistema de archivos es un único árbol jerárquico que comienza en la raíz, representada por una barra inclinada (`/`).

Además, en Linux existe una regla de oro: **"En UNIX/Linux, todo es un archivo"**. Esto significa que documentos, directorios, discos duros, teclados, impresoras e incluso procesos, se representan como archivos en el sistema.

## La Jerarquía Estándar (FHS)

Linux sigue el **Filesystem Hierarchy Standard (FHS)**, que define la estructura principal de directorios y su contenido:

### Directorios Principales en `/` (La Raíz)

- `/` **(Raíz):** El punto de inicio de todo el sistema. Solo el usuario `root` (administrador) tiene permiso de escritura aquí.
- `/bin` **(Binarios):** Contiene los programas (comandos) esenciales que necesitan todos los usuarios (ej: `ls`, `cp`, `cat`, `bash`).
- `/boot` **(Arranque):** Archivos necesarios para iniciar el sistema (el kernel Linux, el gestor de arranque GRUB).
- `/dev` **(Dispositivos - Devices):** Archivos especiales que representan hardware. Por ejemplo, `/dev/sda` suele ser el primer disco duro.
- `/etc` **(Configuración):** Archivos de configuración del sistema y de los programas instalados. (ej: `/etc/passwd` para usuarios, `/etc/ssh/sshd_config` para SSH). ¡Aquí es donde administrarás casi todo!
- `/home` **(Usuarios):** Contiene las carpetas personales de los usuarios. Si tu usuario es "juan", tu carpeta será `/home/juan`. Aquí guardas tus documentos, descargas, código, etc. (Equivalente a `C:\Users\Juan`).
  - _Nota:_ La carpeta del administrador (`root`) no está aquí, sino en `/root`.
- `/lib` **(Librerías):** Bibliotecas compartidas necesarias para los binarios en `/bin` y `/sbin`. (Similar a las DLL en Windows).
- `/media` y `/mnt` **(Montaje):** Puntos de montaje para dispositivos extraíbles (USB, CD-ROM) o sistemas de archivos temporales.
- `/opt` **(Opcional):** Para instalar software comercial o paquetes que no siguen la estructura estándar (ej: Google Chrome, Zoom).
- `/proc` **(Procesos):** Un sistema de archivos virtual que documenta el estado del kernel y los procesos en tiempo real. No ocupa espacio en disco.
- `/root` **(Carpeta de Root):** El directorio personal del superusuario (Administrador).
- `/sbin` **(Binarios del Sistema):** Comandos esenciales para la administración del sistema, reservados para root (ej: `fdisk`, `ifconfig`, `reboot`).
- `/tmp` **(Temporales):** Archivos temporales. Suelen borrarse al reiniciar. ¡Cualquiera puede escribir aquí!
- `/usr` **(Usuario - Unix System Resources):** Contiene la mayoría de las utilidades y aplicaciones de usuario. Es como "Archivos de Programa" en Windows.
  - `/usr/bin`: Programas de usuario no esenciales para el arranque.
  - `/usr/lib`: Librerías para los programas en `/usr/bin`.
  - `/usr/local`: Software que instalas manualmente (compilando código fuente) para no interferir con el gestor de paquetes.
- `/var` **(Variable):** Archivos que cambian constantemente de tamaño o contenido.
  - `/var/log`: Archivos de registro (logs) del sistema. ¡Muy importante para solucionar problemas!
  - `/var/www`: Directorio por defecto para servidores web (Apache/Nginx).

## Diferencias Clave con Windows

| Característica               | Windows                                          | Linux                                                                            |
| :--------------------------- | :----------------------------------------------- | :------------------------------------------------------------------------------- |
| **Separador de directorios** | Backslash (`\`)                                  | Slash (`/`)                                                                      |
| **Raíz**                     | Unidades (`C:\`, `D:\`)                          | Raíz única (`/`)                                                                 |
| **Mayúsculas/Minúsculas**    | No importa (Case-insensitive)                    | **Importa mucho (Case-sensitive)**. `Archivo.txt` y `archivo.txt` son distintos. |
| **Extensiones**              | Obligatorias para saber el tipo (`.exe`, `.txt`) | Opcionales. El tipo se determina por el contenido o permisos.                    |

---

[Anterior: Instalación y Configuración](./tema_0.2_instalacion.md) | [Siguiente: Módulo 1: Fundamentos de la Línea de Comandos](../modulo_1/tema_1.1_navegacion.md)
