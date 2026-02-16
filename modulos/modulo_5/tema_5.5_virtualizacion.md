# Tema 5.5: Virtualización y Contenedores

## Virtualización (KVM/QEMU)

Linux tiene un hipervisor de tipo 1 integrado en el kernel llamado **KVM (Kernel-based Virtual Machine)**. Permite ejecutar múltiples máquinas virtuales (Windows, Linux, etc.) con rendimiento casi nativo.

- **Herramientas:** `virt-manager` (interfaz gráfica), `virsh` (línea de comandos).

## Contenedores (Docker)

A diferencia de las máquinas virtuales, los contenedores comparten el mismo kernel del sistema anfitrión, pero aíslan los procesos y el sistema de archivos. Son mucho más ligeros y rápidos.

### Conceptos Clave

- **Imagen:** Una "foto" inmutable de un sistema con una aplicación instalada. (Ej: `ubuntu:22.04`, `nginx:latest`).
- **Contenedor:** Una instancia ejecutable de una imagen.
- **Dockerfile:** Archivo de texto con instrucciones para construir una imagen.

### Comandos Básicos de Docker

1.  **Ejecutar un contenedor:**

    ```bash
    docker run -it ubuntu bash
    ```

    `-it`: Interactivo y Terminal. Te da una shell dentro del contenedor ubuntu.

2.  **Listar contenedores:**

    ```bash
    docker ps       # Solo los que están corriendo
    docker ps -a    # Todos (incluso los detenidos)
    ```

3.  **Descargar una imagen:**

    ```bash
    docker pull alpine
    ```

4.  **Construir una imagen:**
    ```bash
    docker build -t mi-app:v1 .
    ```

---

[Anterior: Seguridad y Hardening](./tema_5.4_seguridad.md) | [Siguiente: Proyecto Final Integrador](../../proyecto_final.md) | [Volver al Inicio](../../README.md)
