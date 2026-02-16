# Tema 2.3: Gestión de Paquetes

## Conceptos Básicos

En Linux, los programas se instalan desde **repositorios** centralizados (tiendas de aplicaciones muy ordenadas) usando un **gestor de paquetes**.

- **Paquete:** Un archivo comprimido que contiene los binarios del programa, librerías y metadatos.
- **Repositorio:** Servidor donde se almacenan los paquetes.
- **Gestor de Paquetes:** Herramienta que automatiza la descarga, instalación, actualización y resolución de dependencias.

## Comandos Comunes en Ubuntu/Debian (`apt`)

`apt` (Advanced Package Tool) es el gestor de paquetes más popular en distribuciones basadas en Debian (como Ubuntu).

### Actualizar la lista de paquetes

Antes de instalar nada, siempre actualiza la lista local de paquetes disponibles:

```bash
sudo apt update
```

### Actualizar el sistema

Para instalar las últimas versiones de todos los paquetes instalados:

```bash
sudo apt upgrade
```

### Buscar Paquetes

```bash
apt search firefox
```

### Instalar Paquetes

```bash
sudo apt install git vim htop
```

### Eliminar Paquetes

```bash
sudo apt remove firefox       # Borra el programa pero deja la configuración
sudo apt purge firefox        # Borra TODO (programa + configuración)
sudo apt autoremove           # Borra dependencias huérfanas que ya no se usan
```

## Otros Gestores de Paquetes

- **Red Hat / Fedora / CentOS:** Usan `dnf` (o `yum` en versiones antiguas). Los comandos son muy similares (`dnf install`, `dnf update`).
- **Arch Linux:** Usa `pacman`. (`pacman -Syu` para actualizar, `pacman -S paquete` para instalar).

## Paquetes Universales

Recientemente han ganado popularidad formatos que funcionan en cualquier distribución:

- **Snap (Canonical):** `snap install spotify`
- **Flatpak:** `flatpak install flathub org.gimp.GIMP`
- **AppImage:** Archivos que se ejecutan directamente (como los `.exe` portables de Windows).

---

[Anterior: Gestión de Procesos](./tema_2.2_procesos.md) | [Siguiente: Servicios y Systemd](./tema_2.4_servicios.md)
