# Tema 5.3: Compilación de Software y Kernel

## Instalación desde Código Fuente

A veces necesitas una versión de un programa que no está en los repositorios, o con opciones personalizadas. En ese caso, descargas el código fuente y lo compilas.

### El Triángulo Sagrado: `./configure`, `make`, `make install`

La mayoría de los proyectos de código abierto en C/C++ siguen este patrón:

1.  **Descargar y descomprimir:**

    ```bash
    tar -xzvf programa-1.0.tar.gz
    cd programa-1.0
    ```

2.  **Configurar (`./configure`):**
    Este script verifica que tengas todas las librerías necesarias y prepara el proceso de compilación.

    ```bash
    ./configure --prefix=/usr/local
    ```

    _Si falla aquí, te dirá qué librería te falta (haz apt install libloquesea-dev)._

3.  **Compilar (`make`):**
    Traduce el código humano a código máquina.

    ```bash
    make -j4    # -j4 usa 4 núcleos para ir más rápido
    ```

4.  **Instalar (`sudo make install`):**
    Copia los binarios generados a los directorios del sistema (ej: `/usr/local/bin`).
    ```bash
    sudo make install
    ```

## Módulos del Kernel

El kernel de Linux es modular. Puedes cargar y descargar drivers sin reiniciar.

### Comandos de Módulos

- `lsmod`: Lista los módulos cargados actualmente.
- `modinfo nombre_modulo`: Muestra información detallada de un módulo.
- `modprobe nombre_modulo`: Carga un módulo (y sus dependencias).
- `modprobe -r nombre_modulo`: Descarga (elimina) un módulo.

Ejemplo: Cargar driver de WiFi manualmente (raro hoy en día, pero posible).

---

[Anterior: Logs y Monitoreo del Sistema](./tema_5.2_logs.md) | [Siguiente: Seguridad y Hardening](./tema_5.4_seguridad.md)
