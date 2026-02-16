# Tema 0.2: Instalación y Configuración del Entorno

## Introducción

Para aprender Linux, necesitas acceso a un sistema Linux. No es necesario borrar tu sistema operativo actual; existen varias formas de probarlo y utilizarlo de manera segura.

## Opciones de Instalación

### 1. Máquina Virtual (Recomendado para Principiantes)

Una máquina virtual (VM) es un programa que simula una computadora dentro de tu computadora actual. Es la forma más segura de aprender porque si "rompes" algo en Linux, tu sistema principal (Windows/macOS) no se ve afectado.

- **Herramientas:** VirtualBox (gratis), VMware Player (gratis para uso personal).
- **Pros:** Seguro, fácil de crear y destruir, permite probar múltiples distros.
- **Contras:** Requiere recursos de hardware (RAM y CPU) adicionales.

### 2. WSL (Windows Subsystem for Linux)

Si usas Windows 10 u 11, puedes instalar un kernel de Linux real directamente dentro de Windows sin necesidad de una VM completa.

- **Herramientas:** WSL2.
- **Pros:** Muy rápido, integración perfecta con archivos de Windows, bajo consumo de recursos.
- **Contras:** No tiene interfaz gráfica por defecto (aunque ya se puede habilitar), puede ser confuso para gestionar discos físicos.

### 3. Dual Boot (Arranque Dual)

Instalar Linux junto a Windows en el disco duro. Al encender la PC, eliges cuál sistema iniciar.

- **Pros:** Rendimiento nativo total.
- **Contras:** Riesgo de borrar datos de Windows durante la instalación si no se tiene cuidado. Requiere particionar el disco.

### 4. Live USB (Modo Prueba)

Ejecutar Linux desde una memoria USB sin instalar nada en el disco duro.

- **Pros:** No toca el disco duro.
- **Contras:** Lento, los cambios se pierden al reiniciar (a menos que se configure persistencia).

## Guía Rápida: Instalar Ubuntu en VirtualBox

1.  **Descargar ISO:** Ve a [ubuntu.com](https://ubuntu.com/download/desktop) y descarga la última versión LTS (Long Term Support).
2.  **Instalar VirtualBox:** Descarga e instala VirtualBox desde [virtualbox.org](https://www.virtualbox.org/).
3.  **Crear Nueva Máquina:**
    - Abre VirtualBox y haz clic en "Nueva".
    - Nombre: "Ubuntu Curso".
    - Tipo: Linux -> Ubuntu (64-bit).
    - Memoria RAM: Al menos 4096 MB (4GB).
    - Disco Duro: Crear un disco virtual ahora -> VDI -> Reservado dinámicamente -> 25GB o más.
4.  **Iniciar Instalación:**
    - Selecciona la máquina creada y haz clic en "Iniciar".
    - Selecciona el archivo ISO de Ubuntu que descargaste como disco de inicio.
    - Sigue las instrucciones del instalador de Ubuntu (Idioma, Teclado, "Borrar disco e instalar Ubuntu" - ¡Ojo! Esto borra el _disco virtual_, no tu disco real).
5.  **Finalizar:** Reinicia la máquina virtual cuando se te pida y retira el medio de instalación (VirtualBox lo suele hacer automático).

¡Listo! Ya tienes un entorno Linux funcionando.

---

[Anterior: ¿Qué es Linux?](./tema_0.1_que_es_linux.md) | [Siguiente: Estructura del Sistema de Archivos](./tema_0.3_filesystem.md)
