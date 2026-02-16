# Tema 4.1: Introducción a Bash Scripting

## ¿Qué es un Script de Bash?

Un script de Bash es simplemente un archivo de texto que contiene una serie de comandos que la terminal ejecuta en orden. Es la forma principal de automatizar tareas en Linux.

## Estructura Básica

### El Shebang (`#!`)

Todo script debe comenzar con una línea especial llamada "Shebang", que le dice al sistema qué intérprete usar.

```bash
#!/bin/bash

echo "Hola Mundo desde un script"
```

### Ejecutar un Script

1.  Crear el archivo: `nano hola.sh`
2.  Escribir el código.
3.  Dar permisos de ejecución: `chmod +x hola.sh`
4.  Ejecutar: `./hola.sh`

## Variables

Puedes almacenar valores para usarlos después. No se usan espacios alrededor del `=`.

```bash
#!/bin/bash

NOMBRE="Juan"
EDAD=25

echo "Hola, mi nombre es $NOMBRE y tengo $EDAD años."
```

### Variables Especiales

- `$0`: El nombre del script.
- `$1`, `$2`, ...: Los argumentos pasados al script.
- `$#`: Número total de argumentos.
- `$?`: Código de salida del último comando ejecutado (0 = éxito, otro = error).

**Ejemplo:** `script.sh archivo.txt`

- `$1` sería "archivo.txt".

---

[Anterior: Firewall Básico](../modulo_3/tema_3.4_firewall.md) | [Siguiente: Estructuras de Control](./tema_4.2_control.md)
