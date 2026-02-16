# Ejercicios - Módulo 1: Fundamentos de la Línea de Comandos

## Ejercicio 1.1: Navegación y Gestión de Archivos

**Objetivo:** Dominar los comandos básicos de navegación y manipulación de archivos.

1. Crea la siguiente estructura de directorios en tu home:
   ```
   ~/practica_linux/
   ├── documentos/
   │   ├── notas/
   │   └── reportes/
   ├── scripts/
   └── backups/
   ```
2. Dentro de `notas/`, crea tres archivos: `dia1.txt`, `dia2.txt`, `dia3.txt`.
3. Copia `dia1.txt` a `backups/` con el nombre `dia1_backup.txt`.
4. Mueve `dia3.txt` a `reportes/`.
5. Renombra `dia2.txt` a `resumen.txt`.
6. Elimina el directorio `reportes/` y todo su contenido.
7. Verifica la estructura final con `ls -R ~/practica_linux/`.

---

## Ejercicio 1.2: Visualización y Edición

**Objetivo:** Practicar la lectura y edición de archivos desde la terminal.

1. Crea un archivo `poema.txt` con al menos 20 líneas de texto (puedes usar `nano` o `vim`).
2. Muestra solo las primeras 5 líneas con `head`.
3. Muestra solo las últimas 3 líneas con `tail`.
4. Cuenta cuántas líneas, palabras y caracteres tiene el archivo con `wc`.
5. Busca una palabra específica dentro del archivo con `grep`.
6. Ordena las líneas alfabéticamente con `sort` y guarda el resultado en `poema_ordenado.txt`.

---

## Ejercicio 1.3: Permisos y Propiedad

**Objetivo:** Comprender y manipular permisos de archivos.

1. Crea un archivo `secreto.txt` con contenido sensible.
2. Verifica sus permisos actuales con `ls -l`.
3. Cambia los permisos para que solo el propietario pueda leerlo y escribirlo: `chmod 600 secreto.txt`.
4. Crea un script `saludo.sh` que imprima "Hola Mundo".
5. Intenta ejecutarlo con `./saludo.sh`. ¿Qué pasa?
6. Dale permiso de ejecución con `chmod +x saludo.sh` y ejecútalo de nuevo.
7. Usando notación numérica, establece los permisos `rwxr-xr--` en `saludo.sh`. ¿Qué número corresponde?

**Pregunta:** Si un archivo tiene permisos `644`, ¿quién puede hacer qué?

---

## Ejercicio 1.4: Redirecciones y Tuberías

**Objetivo:** Dominar el flujo de datos entre comandos.

1. Lista todos los archivos de `/etc` y guarda la salida en `lista_etc.txt`.
2. Busca todos los archivos que contengan "conf" en su nombre dentro de `lista_etc.txt`.
3. Cuenta cuántos archivos `.conf` hay en `/etc` usando tuberías:
   ```bash
   ls /etc | grep ".conf" | wc -l
   ```
4. Ejecuta un comando que no exista y redirige el error a `errores.log`.
5. Combina stdout y stderr en un solo archivo `todo.log`:
   ```bash
   ls /etc /noexiste &> todo.log
   ```
6. Crea un pipeline que:
   - Liste los procesos en ejecución (`ps aux`)
   - Filtre solo los del usuario actual (`grep $USER`)
   - Cuente cuántos son (`wc -l`)

---

[Volver al README](../README.md)
