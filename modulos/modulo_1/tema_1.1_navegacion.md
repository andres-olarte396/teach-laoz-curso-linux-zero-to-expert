# Tema 1.1: Navegación y Gestión de Archivos

## Introducción a la Terminal

La terminal (o consola) es la herramienta más poderosa de Linux. Aunque al principio puede intimidar, su uso es mucho más rápido y preciso que hacer clics en una interfaz gráfica. El intérprete de comandos por defecto en la mayoría de los sistemas Linux se llama **Bash**.

**Prompt:** Cuando abres la terminal, verás algo como `usuario@maquina:~$`.

- `~` indica que estás en tu directorio personal (`/home/usuario`).
- `$` indica que eres un usuario normal. Si fuera `#`, serías el administrador (root).

## Comandos Básicos de Navegación

### `pwd` (Print Working Directory)

Te dice en qué directorio estás actualmente.

```bash
$ pwd
/home/usuario
```

### `ls` (List)

Lista el contenido del directorio actual.

```bash
$ ls
Documentos  Descargas  Imágenes  Música
```

- **Opciones útiles:**
  - `ls -l`: Lista detallada (permisos, tamaño, fecha).
  - `ls -a`: Muestra archivos ocultos (los que empiezan con un punto `.`).
  - `ls -lh`: Lista detallada con tamaños legibles para humanos (ej: 4K, 23M).

### `cd` (Change Directory)

Cambia al directorio especificado.

```bash
$ cd Documentos       # Entra en la carpeta Documentos
$ cd /var/log         # Va a la ruta absoluta /var/log
$ cd ..               # Sube un nivel (al directorio padre)
$ cd ~                # Vuelve a tu carpeta personal (home)
$ cd -                # Vuelve al directorio anterior
```

## Gestión de Archivos y Directorios

### `mkdir` (Make Directory)

Crea una nueva carpeta.

```bash
$ mkdir Proyectos
$ mkdir -p Proyectos/CursoLinux/Modulo1  # Crea toda la estructura de carpetas
```

### `touch`

Crea un archivo vacío o actualiza la fecha de modificación si ya existe.

```bash
$ touch archivo.txt
```

### `cp` (Copy)

Copia archivos o directorios.

```bash
$ cp archivo.txt copia.txt          # Copia archivo
$ cp -r Carpeta CarpetaCopia        # Copia directorio recursivamente
```

### `mv` (Move)

Mueve archivos (o los renombra).

```bash
$ mv archivo.txt documento.txt      # Renombra archivo.txt a documento.txt
$ mv documento.txt /tmp/            # Mueve el archivo a /tmp
```

### `rm` (Remove)

Borra archivos. **¡CUIDADO! En Linux no hay papelera de reciclaje por defecto en la terminal.**

```bash
$ rm archivo.txt
$ rm -r Carpeta                     # Borra directorio y su contenido
$ rm -rf Carpeta                    # Borra forzado y recursivo (¡PELIGRO!)
```

---

[Anterior: Estructura del Sistema de Archivos](../modulo_0/tema_0.3_filesystem.md) | [Siguiente: Visualización y Edición de Archivos](./tema_1.2_archivos.md)
