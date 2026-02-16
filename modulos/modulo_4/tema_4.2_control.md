# Tema 4.2: Estructuras de Control

## Condicionales (`if`)

Permiten tomar decisiones basadas en condiciones.

```bash
#!/bin/bash

EDAD=18

if [ $EDAD -ge 18 ]; then
    echo "Eres mayor de edad."
else
    echo "Eres menor de edad."
fi
```

### Operadores de Comparación

- **Números:**
  - `-eq`: Igual (Equal)
  - `-ne`: No igual (Not Equal)
  - `-gt`: Mayor que (Greater Than)
  - `-lt`: Menor que (Less Than)
  - `-ge`: Mayor o igual (Greater or Equal)
  - `-le`: Menor o igual (Less or Equal)
- **Cadenas:**
  - `=`: Igual
  - `!=`: No igual
  - `-z`: Cadena vacía
- **Archivos:**
  - `-f`: Existe y es un archivo.
  - `-d`: Existe y es un directorio.
  - `-e`: Existe (sea lo que sea).

## Bucles (`for`)

Iteran sobre una lista de elementos.

```bash
#!/bin/bash

# Iterar sobre una lista
for FRUTA in Manzana Pera Banano; do
    echo "Me gusta la $FRUTA"
done

# Iterar sobre archivos
for ARCHIVO in *.txt; do
    echo "Encontré el archivo: $ARCHIVO"
done
```

## Bucles (`while`)

Se repiten mientras una condición sea verdadera.

```bash
#!/bin/bash

CONTADOR=1

while [ $CONTADOR -le 5 ]; do
    echo "El contador es $CONTADOR"
    # Incrementar contador (sintaxis aritmética)
    ((CONTADOR++))
done
```

---

[Anterior: Introducción a Bash Scripting](./tema_4.1_bash_intro.md) | [Siguiente: Funciones y Manejo de Errores](./tema_4.3_funciones.md)
