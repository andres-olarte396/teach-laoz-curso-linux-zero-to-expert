# Tema 1.4: Redirecciones y Tuberías

## Flujos de Datos

En Linux, los comandos reciben datos y envían resultados a través de flujos:

1.  **Entrada Estándar (stdin):** Generalmente el teclado.
2.  **Salida Estándar (stdout):** Generalmente la pantalla.
3.  **Error Estándar (stderr):** Mensajes de error, también a la pantalla por defecto.

## Redirecciones

Podemos cambiar a dónde van estos flujos.

### Salida a Archivo (`>` y `>>`)

- `>`: Redirige la salida a un archivo, **sobrescribiéndolo**.
- `>>`: Redirige la salida a un archivo, **agregando al final**.

```bash
$ ls > lista_archivos.txt      # Guarda la lista en el archivo
$ echo "Nueva línea" >> notas.txt   # Añade texto al final
```

### Entrada desde Archivo (`<`)

Alimenta un comando con el contenido de un archivo.

```bash
$ sort < lista_nombres.txt
```

## Tuberías (Pipes `|`)

El símbolo `|` (pipe) es mágico. Toma la salida (stdout) del comando a su izquierda y la convierte en la entrada (stdin) del comando a su derecha.

```bash
$ ls -l | less            # Muestra el listado largo paginado
$ cat archivo.txt | grep "error"    # Busca la palabra "error" en el archivo
```

### Comandos útiles con Tuberías

#### `grep`

Filtra líneas que coinciden con un patrón.

```bash
$ ps aux | grep firefox   # Busca el proceso de firefox
```

#### `sort` y `uniq`

Ordena líneas y elimina duplicados.

```bash
$ cat nombres.txt | sort | uniq
```

#### `wc` (Word Count)

Cuenta líneas, palabras y caracteres.

```bash
$ ls | wc -l              # Cuenta cuántos archivos hay en el directorio
```

---

[Anterior: Permisos y Propiedad](./tema_1.3_permisos.md) | [Siguiente: Módulo 2: Administración del Sistema](../modulo_2/tema_2.1_usuarios.md)
