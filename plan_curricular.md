# ARQUITECTURA CURRICULAR: Curso Linux de 0 a Experto

## METADATA

- **Complejidad**: Alta (Progresión 0 a Experto)
- **Duración estimada**: 60-80 horas
- **Audiencia objetivo**: Estudiantes, desarrolladores y aspirantes a administradores de sistemas que deseen dominar Linux desde cero.
- **Prerrequisitos obligatorios**:
  1. Acceso a una computadora (Windows, Mac o Linux)
  2. Conexión a internet
  3. Curiosidad y disposición para aprender
- **Fecha de diseño**: 2026-02-15

---

## OBJETIVOS GENERALES DEL CURSO

1. **Comprender** la filosofía, historia y estructura del sistema operativo Linux.
2. **Dominar** la línea de comandos (Bash) para la gestión eficiente de archivos y procesos.
3. **Administrar** usuarios, grupos, permisos y servicios del sistema.
4. **Configurar** y diagnosticar redes, conexiones SSH y firewalls.
5. **Automatizar** tareas repetitivas mediante Bash Scripting y Cron.
6. **Implementar** medidas de seguridad y hardening en servidores.
7. **Gestionar** almacenamiento avanzado, logs y compilación de software.

---

## ESTRUCTURA MODULAR

### MÓDULO 0: Introducción y Preparación

**Duración**: 4-6 horas
**Objetivo**: Establecer fundamentos y preparar el entorno de trabajo.

#### TEMA 0.1: ¿Qué es Linux?

- **Objetivo**: Comprender la naturaleza de Linux, su historia y las diferencias entre distribuciones.
- **Tipo**: Teoría

#### TEMA 0.2: Instalación y Configuración del Entorno

- **Objetivo**: Instalar una distribución Linux (Ubuntu) utilizando VirtualBox o WSL.
- **Tipo**: Práctica

#### TEMA 0.3: Estructura del Sistema de Archivos

- **Objetivo**: Entender la jerarquía de directorios estándar (FHS) y la diferencia con Windows.
- **Tipo**: Teoría

---

### MÓDULO 1: Fundamentos de la Línea de Comandos (Bash)

**Duración**: 8-10 horas
**Objetivo**: Adquirir fluidez en el uso de la terminal para operaciones básicas.

#### TEMA 1.1: Navegación y Gestión de Archivos

- **Objetivo**: Moverse por el sistema de archivos, crear, copiar, mover y borrar archivos y directorios.
- **Tipo**: Práctica

#### TEMA 1.2: Visualización y Edición de Archivos

- **Objetivo**: Leer contenidos de archivos y editarlos con editores de texto en terminal (nano, vim).
- **Tipo**: Práctica

#### TEMA 1.3: Permisos y Propiedad

- **Objetivo**: Comprender y modificar los permisos de lectura, escritura y ejecución (chmod, chown).
- **Tipo**: Práctica

#### TEMA 1.4: Redirecciones y Tuberías

- **Objetivo**: Manipular flujos de entrada y salida (stdin, stdout, stderr) y conectar comandos.
- **Tipo**: Práctica

---

### MÓDULO 2: Administración del Sistema

**Duración**: 10-12 horas
**Objetivo**: Realizar tareas administrativas esenciales de gestión de usuarios, software y procesos.

#### TEMA 2.1: Gestión de Usuarios y Grupos Avanzada

- **Objetivo**: Crear, modificar y eliminar usuarios y grupos. Archivos `/etc/passwd` y `/etc/shadow`.
- **Tipo**: Práctica

#### TEMA 2.2: Gestión de Procesos

- **Objetivo**: Monitorizar, priorizar y finalizar procesos (ps, top, kill, systemd).
- **Tipo**: Práctica

#### TEMA 2.3: Gestión de Paquetes

- **Objetivo**: Instalar, actualizar y eliminar software utilizando gestores de paquetes (apt, dnf).
- **Tipo**: Práctica

#### TEMA 2.4: Servicios y Systemd

- **Objetivo**: Gestionar servicios del sistema (iniciar, detener, habilitar al arranque).
- **Tipo**: Práctica

---

### MÓDULO 3: Redes y Conectividad

**Duración**: 10-12 horas
**Objetivo**: Configurar redes y gestionar conexiones remotas seguras.

#### TEMA 3.1: Configuración de Red

- **Objetivo**: Configurar interfaces de red, direcciones IP y DNS.
- **Tipo**: Práctica

#### TEMA 3.2: SSH y Acceso Remoto

- **Objetivo**: Conectar de forma segura a servidores remotos, transferir archivos (scp) y gestionar claves SSH.
- **Tipo**: Práctica

#### TEMA 3.3: Diagnóstico de Red

- **Objetivo**: Identificar y solucionar problemas de red (ping, traceroute, netstat, curl).
- **Tipo**: Práctica

#### TEMA 3.4: Firewall Básico

- **Objetivo**: Configurar reglas básicas de firewall (UFW, iptables).
- **Tipo**: Práctica

---

### MÓDULO 4: Scripting y Automatización

**Duración**: 12-14 horas
**Objetivo**: Automatizar tareas mediante scripts de Bash y programación de trabajos.

#### TEMA 4.1: Introducción a Bash Scripting

- **Objetivo**: Escribir scripts básicos, variables y ejecución.
- **Tipo**: Práctica

#### TEMA 4.2: Estructuras de Control

- **Objetivo**: Usar condicionales (if/else) y bucles (for, while) en scripts.
- **Tipo**: Práctica

#### TEMA 4.3: Funciones y Manejo de Errores

- **Objetivo**: Modularizar scripts y gestionar errores de ejecución.
- **Tipo**: Práctica

#### TEMA 4.4: Programación de Tareas con Cron

- **Objetivo**: Programar la ejecución automática de scripts y comandos en horarios específicos.
- **Tipo**: Práctica

---

### MÓDULO 5: Temas Avanzados y Experto

**Duración**: 14-16 horas
**Objetivo**: Profundizar en temas de almacenamiento, seguridad y kernel.

#### TEMA 5.1: Gestión de Discos y Sistemas de Archivos

- **Objetivo**: Particionar discos, formatear y montar sistemas de archivos. LVM.
- **Tipo**: Práctica

#### TEMA 5.2: Logs y Monitoreo del Sistema

- **Objetivo**: Analizar logs del sistema para auditoría y troubleshooting.
- **Tipo**: Práctica

#### TEMA 5.3: Compilación de Software y Kernel

- **Objetivo**: Compilar programas desde código fuente y entender la gestión de módulos del kernel.
- **Tipo**: Práctica

#### TEMA 5.4: Seguridad y Hardening

- **Objetivo**: Aplicar prácticas de seguridad avanzadas (Fail2Ban, auditoría).
- **Tipo**: Práctica

#### TEMA 5.5: Virtualización y Contenedores

- **Objetivo**: Introducción a la virtualización (KVM) y contenedores (Docker).
- **Tipo**: Práctica
