# Tema 4.3: Funciones y Manejo de Errores

## Funciones

Las funciones permiten organizar el código en bloques reutilizables. Esto hace que los scripts sean más legibles y fáciles de mantener.

```bash
#!/bin/bash

# Definición de la función
saludar() {
    local NOMBRE=$1
    echo "¡Hola $NOMBRE!"
}

# Llamada a la función
saludar "Carlos"
saludar "Ana"
```

El uso de `local` es recomendado para evitar colisiones de variables globales.

## Manejo de Errores con `set`

Cuando un script falla, por defecto Bash sigue ejecutando las siguientes líneas. Esto puede ser desastroso.

Para cambiar este comportamiento, usa `set -e` al inicio del script.

```bash
#!/bin/bash
set -e

# Si este comando falla, el script se detiene inmediatamente
comando_que_no_existe

echo "Esta línea nunca se ejecutará si lo anterior falla."
```

Otros modos útiles:

- `set -u`: Trata el uso de variables no definidas como un error.
- `set -o pipefail`: Detecta errores incluso dentro de tuberías (`|`).

## Códigos de Salida (Exit Codes)

Puedes usar `exit` para indicar si el script terminó bien o mal.

```bash
if [ -f "archivo_importante.txt" ]; then
    echo "Todo bien."
    exit 0
else
    echo "Error: Falta el archivo."
    exit 1
fi
```

## Depuración (Debugging)

Para ver qué está haciendo el script paso a paso, ejecútalo con `-x`:

```bash
bash -x script.sh
```

---

[Anterior: Estructuras de Control](./tema_4.2_control.md) | [Siguiente: Programación de Tareas con Cron](./tema_4.4_cron.md)
