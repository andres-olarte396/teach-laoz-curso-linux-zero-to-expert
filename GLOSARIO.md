# Glosario de Términos Linux

Referencia rápida de los términos más importantes que encontrarás a lo largo del curso.

---

## A

- **Alias:** Atajo personalizado para un comando o combinación de comandos. Se define con `alias nombre='comando'`.
- **APT (Advanced Package Tool):** Gestor de paquetes de distribuciones basadas en Debian/Ubuntu.
- **Archivo oculto:** Archivo cuyo nombre comienza con un punto (`.`). No se muestra con `ls` a menos que se use la opción `-a`.

## B

- **Bash (Bourne Again Shell):** Intérprete de comandos por defecto en la mayoría de distribuciones Linux.
- **Binario:** Archivo ejecutable compilado a partir de código fuente.
- **Boot:** Proceso de arranque del sistema operativo.
- **Bootloader:** Programa que carga el kernel en memoria durante el arranque (ej: GRUB).

## C

- **CLI (Command Line Interface):** Interfaz de línea de comandos; interacción con el sistema mediante texto.
- **Contenedor:** Entorno aislado y ligero que comparte el kernel del sistema anfitrión (ej: Docker).
- **Cron:** Servicio que ejecuta tareas programadas automáticamente en horarios definidos.
- **Crontab:** Archivo de configuración de cron donde se definen las tareas programadas.

## D

- **Daemon:** Proceso que corre en segundo plano sin interacción directa del usuario (ej: `sshd`, `httpd`).
- **Distro (Distribución):** Sistema operativo completo basado en el kernel Linux con software adicional (ej: Ubuntu, Fedora).
- **DNF:** Gestor de paquetes de distribuciones basadas en Red Hat/Fedora.
- **Docker:** Plataforma de contenedores para empaquetar y ejecutar aplicaciones de forma aislada.

## E

- **EOF (End of File):** Marca que indica el final de un archivo o flujo de datos.
- **Exit code:** Código numérico que devuelve un comando al terminar. `0` = éxito, cualquier otro = error.

## F

- **FHS (Filesystem Hierarchy Standard):** Estándar que define la estructura de directorios en Linux.
- **Firewall:** Sistema que filtra el tráfico de red según reglas definidas (ej: UFW, iptables).
- **Fork:** Copia de un proceso creada por el sistema operativo.

## G

- **GNU:** Proyecto de software libre iniciado por Richard Stallman. Provee las herramientas que complementan al kernel Linux.
- **GPL (General Public License):** Licencia de software libre que garantiza las cuatro libertades fundamentales.
- **GRUB:** Bootloader estándar en la mayoría de distribuciones Linux.
- **Grupo:** Conjunto de usuarios que comparten permisos sobre archivos y recursos.

## H

- **Hardening:** Proceso de reforzar la seguridad de un sistema reduciendo su superficie de ataque.
- **Home:** Directorio personal del usuario (`/home/usuario`), representado con `~`.

## I

- **Inode:** Estructura de datos que almacena la metadata de un archivo (permisos, propietario, ubicación en disco).
- **IP (Internet Protocol):** Protocolo que asigna direcciones a dispositivos en una red.
- **iptables:** Herramienta de bajo nivel para configurar reglas de firewall en Linux.

## K

- **Kernel:** Núcleo del sistema operativo que gestiona hardware, memoria, procesos y comunicación entre software y hardware.
- **KVM (Kernel-based Virtual Machine):** Hipervisor integrado en el kernel Linux para ejecutar máquinas virtuales.

## L

- **LVM (Logical Volume Manager):** Sistema de gestión de almacenamiento que permite redimensionar particiones de forma flexible.
- **Log:** Archivo de registro que almacena eventos y actividades del sistema o de una aplicación.

## M

- **Man page:** Página del manual de un comando. Se accede con `man nombre_comando`.
- **Montar:** Hacer accesible un sistema de archivos (disco, USB, partición) en un punto del árbol de directorios.
- **Módulo del kernel:** Pieza de código que se puede cargar o descargar del kernel en tiempo de ejecución.

## N

- **Nano:** Editor de texto en terminal, sencillo y amigable para principiantes.

## O

- **Open Source:** Modelo de desarrollo donde el código fuente es público y cualquiera puede contribuir.

## P

- **PATH:** Variable de entorno que lista los directorios donde el sistema busca comandos ejecutables.
- **Paquete:** Archivo que contiene software listo para instalar, con sus dependencias declaradas.
- **Permiso:** Regla que define quién puede leer, escribir o ejecutar un archivo (lectura `r`, escritura `w`, ejecución `x`).
- **PID (Process ID):** Número único que identifica a cada proceso en ejecución.
- **Pipe (`|`):** Operador que envía la salida de un comando como entrada del siguiente.
- **Prompt:** Indicador visual en la terminal que muestra que el sistema espera un comando.
- **Proceso:** Instancia de un programa en ejecución.

## R

- **Redirección:** Mecanismo para enviar la salida de un comando a un archivo (`>`, `>>`) o usar un archivo como entrada (`<`).
- **Root:** Usuario administrador con permisos totales sobre el sistema. También el directorio raíz `/`.
- **RPM:** Formato de paquetes utilizado por distribuciones basadas en Red Hat.

## S

- **SCP (Secure Copy):** Comando para copiar archivos de forma segura entre equipos mediante SSH.
- **SELinux:** Sistema de control de acceso obligatorio que añade una capa extra de seguridad al kernel.
- **Shell:** Programa que interpreta los comandos del usuario y los ejecuta (ej: Bash, Zsh, Fish).
- **Shebang (`#!`):** Primera línea de un script que indica al sistema qué intérprete utilizar.
- **SSH (Secure Shell):** Protocolo para conectarse de forma segura y cifrada a equipos remotos.
- **Stderr:** Flujo de salida estándar de error (file descriptor 2).
- **Stdin:** Flujo de entrada estándar (file descriptor 0).
- **Stdout:** Flujo de salida estándar (file descriptor 1).
- **Sudo:** Comando que permite ejecutar acciones con privilegios de administrador (root).
- **Systemd:** Sistema de inicio y gestor de servicios moderno utilizado en la mayoría de distribuciones.

## T

- **Terminal:** Aplicación que proporciona acceso a la shell (línea de comandos).
- **TTY:** Terminal de texto, originalmente referida a terminales físicas, ahora a consolas virtuales.

## U

- **UFW (Uncomplicated Firewall):** Interfaz simplificada para configurar iptables en Ubuntu/Debian.
- **UID (User ID):** Número único que identifica a cada usuario en el sistema.
- **Umask:** Máscara que define los permisos por defecto para archivos y directorios nuevos.

## V

- **Vim:** Editor de texto avanzado en terminal, potente pero con curva de aprendizaje pronunciada.
- **Variable de entorno:** Par clave-valor disponible para todos los procesos del sistema (ej: `PATH`, `HOME`).

## W

- **Wildcard (comodín):** Caracteres especiales para hacer coincidencias de patrones (`*` = cualquier cosa, `?` = un carácter).
- **WSL (Windows Subsystem for Linux):** Capa de compatibilidad que permite ejecutar Linux dentro de Windows.

---

[Volver al inicio](README.md)
