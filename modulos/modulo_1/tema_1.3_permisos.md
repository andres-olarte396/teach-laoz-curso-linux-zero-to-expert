# Tema 1.3: Permisos y Propiedad

## Entendiendo los Permisos

En Linux, cada archivo y directorio tiene permisos asociados para tres categorías de usuarios:

1.  **Usuario (u - User):** El propietario del archivo.
2.  **Grupo (g - Group):** El grupo al que pertenece el archivo.
3.  **Otros (o - Others):** Cualquier otro usuario del sistema.

### Tipos de Permisos

- **Lectura (r - Read):**
  - Archivo: Ver su contenido.
  - Directorio: Listar su contenido (`ls`).
- **Escritura (w - Write):**
  - Archivo: Modificar su contenido.
  - Directorio: Crear o borrar archivos dentro de él.
- **Ejecución (x - Execute):**
  - Archivo: Ejecutarlo como un programa.
  - Directorio: Entrar en él (`cd`).

### Interpretando `ls -l`

```bash
$ ls -l archivo.txt
-rw-r--r-- 1 juan usuarios 1024 Feb 15 14:00 archivo.txt
```

- `-`: Tipo de archivo (`-` es archivo, `d` es directorio).
- `rw-`: Permisos del Usuario (Lee y Escribe).
- `r--`: Permisos del Grupo (Solo Lee).
- `r--`: Permisos de Otros (Solo Lee).
- `juan`: Usuario propietario.
- `usuarios`: Grupo propietario.

## Cambiando Permisos (`chmod`)

### Modo Simbólico

```bash
$ chmod u+x script.sh       # Dar ejecución al usuario
$ chmod g-w archivo.txt     # Quitar escritura al grupo
$ chmod o=r archivo.txt     # Fijar lectura para otros
$ chmod a+r archivo.txt     # Dar lectura a todos (all)
```

### Modo Octal (Numérico)

- r = 4
- w = 2
- x = 1

Ejemplos comunes:

- `777` (rwx rwx rwx): Todos tienen control total (¡Peligroso!).
- `755` (rwx r-x r-x): Dueño todo, los demás leen y ejecutan.
- `644` (rw- r-- r--): Dueño lee/escribe, los demás solo leen.

```bash
$ chmod 755 script.sh
```

## Cambiando Propietario (`chown`)

Solo el superusuario (`root`) puede cambiar el dueño de un archivo.

```bash
$ sudo chown maria archivo.txt          # Cambia dueño a maria
$ sudo chown maria:admins archivo.txt   # Cambia dueño a maria y grupo a admins
$ sudo chown -R maria carpeta/          # Cambia recursivamente
```

---

[Anterior: Visualización y Edición de Archivos](./tema_1.2_archivos.md) | [Siguiente: Redirecciones y Tuberías](./tema_1.4_redirecciones.md)
