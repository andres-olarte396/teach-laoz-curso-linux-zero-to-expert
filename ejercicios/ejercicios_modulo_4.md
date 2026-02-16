# Ejercicios - Módulo 4: Scripting y Automatización

## Ejercicio 4.1: Scripts Básicos

**Objetivo:** Escribir y ejecutar scripts de Bash fundamentales.

### Ejercicio A: Script de información del sistema
Crea un script `info_sistema.sh` que muestre:
- Nombre del host
- Sistema operativo y versión del kernel
- Fecha y hora actual
- Usuario actual
- Directorio de trabajo
- Espacio en disco disponible
- Memoria RAM en uso

### Ejercicio B: Script con argumentos
Crea un script `saludo.sh` que:
1. Reciba un nombre como argumento: `./saludo.sh Juan`
2. Si no recibe argumento, muestre: "Uso: ./saludo.sh <nombre>"
3. Si recibe argumento, muestre: "Hola, Juan! Bienvenido al sistema."
4. Muestre el código de salida al final.

### Ejercicio C: Calculadora simple
Crea un script `calculadora.sh` que reciba tres argumentos (número, operador, número) y muestre el resultado:
```bash
./calculadora.sh 10 + 5    # Resultado: 15
./calculadora.sh 20 - 8    # Resultado: 12
./calculadora.sh 6 x 3     # Resultado: 18
```

---

## Ejercicio 4.2: Estructuras de Control

**Objetivo:** Usar condicionales y bucles en scripts.

### Ejercicio A: Verificador de archivos
Crea un script `verificar.sh` que reciba una ruta como argumento y determine:
- Si es un archivo o un directorio
- Si existe o no
- Si tiene permisos de lectura, escritura y ejecución

### Ejercicio B: Generador de tabla de multiplicar
Crea un script `tabla.sh` que reciba un número y muestre su tabla de multiplicar del 1 al 10:
```
./tabla.sh 7
7 x 1 = 7
7 x 2 = 14
...
7 x 10 = 70
```

### Ejercicio C: Monitor de directorio
Crea un script `monitor.sh` que:
1. Reciba un directorio como argumento.
2. Cuente cuántos archivos y cuántos directorios contiene.
3. Muestre el archivo más grande.
4. Muestre el archivo modificado más recientemente.

---

## Ejercicio 4.3: Funciones y Manejo de Errores

**Objetivo:** Crear scripts modulares y robustos.

### Ejercicio A: Librería de funciones
Crea un archivo `utils.sh` con las siguientes funciones:
- `log_info "mensaje"` - Imprime mensaje con timestamp en verde.
- `log_error "mensaje"` - Imprime mensaje con timestamp en rojo.
- `archivo_existe "ruta"` - Retorna 0 si existe, 1 si no.
- `es_numero "valor"` - Retorna 0 si es número, 1 si no.

Crea un script `principal.sh` que importe `utils.sh` con `source` y use las funciones.

### Ejercicio B: Backup con validación
Crea un script `backup.sh` que:
1. Reciba como argumento un directorio a respaldar.
2. Valide que el directorio existe (si no, muestra error y sale con código 1).
3. Cree un archivo `.tar.gz` con la fecha en el nombre: `backup_2026-02-15.tar.gz`.
4. Verifique que el backup se creó correctamente.
5. Muestre el tamaño del archivo resultante.
6. Use `set -e` para detener la ejecución en caso de error.

---

## Ejercicio 4.4: Automatización con Cron

**Objetivo:** Programar la ejecución automática de tareas.

1. Crea un script `registro_uso.sh` que guarde en `/tmp/uso_sistema.log`:
   - Fecha y hora
   - Uso de CPU (puedes usar `top -bn1 | head -5`)
   - Uso de memoria
   - Espacio en disco
2. Programa el script para que se ejecute cada 5 minutos usando crontab:
   ```bash
   crontab -e
   # Agrega: */5 * * * * /ruta/registro_uso.sh
   ```
3. Espera 15 minutos y verifica que el log tiene al menos 3 entradas.
4. Crea una segunda tarea cron que elimine archivos `.tmp` de `/tmp` todos los domingos a las 3:00 AM.
5. Lista tus tareas cron activas con `crontab -l`.

**Pregunta:** ¿Qué significa cada campo en la expresión cron `30 2 * * 1`?

---

[Volver al README](../README.md)
