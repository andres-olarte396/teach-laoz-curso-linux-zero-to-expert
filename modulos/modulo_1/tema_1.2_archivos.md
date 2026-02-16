# Tema 1.2: Visualización y Edición de Archivos

## Visualización de Contenido

### `cat` (Concatenate)

Muestra todo el contenido de un archivo en la pantalla. Útil para archivos pequeños.

```bash
$ cat nota.txt
Hola mundo
```

### `less`

Permite ver el contenido de un archivo paginado (scroll). Es ideal para archivos grandes.

- Usa las flechas para subir/bajar.
- Presiona `q` para salir.

### `head` y `tail`

- `head archivo.txt`: Muestra las primeras 10 líneas.
- `tail archivo.txt`: Muestra las últimas 10 líneas.
- `tail -f /var/log/syslog`: Muestra las últimas líneas y se queda esperando nuevas. ¡Genial para ver logs en tiempo real!

## Edición de Archivos en Terminal

En Linux, a menudo necesitarás editar archivos de configuración sin interfaz gráfica.

### `nano`

El editor más fácil para principiantes.

```bash
$ nano archivo.txt
```

- Escribe directamente.
- `Ctrl + O` para Guardar (Write Out).
- `Ctrl + X` para Salir.

### `vim` (o `vi`)

Un editor muy potente pero con una curva de aprendizaje alta. Tiene modos:

1.  **Modo Normal:** Para navegar. (Presiona `Esc` para volver aquí).
2.  **Modo Insertar:** Para escribir. (Presiona `i` para entrar).
3.  **Modo Comando:** Para guardar/salir. (Presiona `:`. Ej: `:wq` guarda y sale, `:q!` sale sin guardar).

### `touch` vs Editores

Recuerda: `touch` solo crea archivos vacíos. Para agregar contenido, necesitas un editor (`nano`, `vim`) o redirecciones (veremos esto en el Tema 1.4).

---

[Anterior: Navegación y Gestión de Archivos](./tema_1.1_navegacion.md) | [Siguiente: Permisos y Propiedad](./tema_1.3_permisos.md)
