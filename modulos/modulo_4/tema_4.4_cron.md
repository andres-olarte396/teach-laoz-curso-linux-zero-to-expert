# Tema 4.4: Programación de Tareas con Cron

## ¿Qué es Cron?

Cron es el planificador de tareas de Linux. Permite ejecutar comandos o scripts automáticamente en horarios específicos (diariamente, semanalmente, cada hora, etc.).

El archivo donde se definen estas tareas se llama **crontab**.

## Editar Crontab

Cada usuario tiene su propio crontab. Para editarlo:

```bash
crontab -e
```

(La primera vez te pedirá elegir un editor, elige `nano` si eres principiante).

## Sintaxis de Cron

Una línea de Cron tiene 5 campos de tiempo seguidos del comando:

```
# Minuto  Hora  DíaMes  Mes  DíaSemana  Comando
  30      08    *       *    1          /home/juan/backup.sh
```

Esto ejecutaría `backup.sh` a las **08:30 a.m. todos los lunes**.

### Referencia Rápida

- `*` : Cualquier valor.
- `,` : Lista de valores (1,3,5).
- `-` : Rango (1-5).
- `/` : Paso (\*/5 = cada 5 minutos).

### Ejemplos Comunes

- `@reboot`: Ejecutar al iniciar el sistema.
- `0 0 * * *`: Todos los días a medianoche.
- `0 12 1 * *`: El primer día de cada mes a las 12:00.
- `*/15 * * * *`: Cada 15 minutos.

## Logs de Cron

Si algo falla en Cron, es difícil saberlo porque no tiene salida en pantalla. Por defecto, Cron envía la salida por correo local (`/var/mail/usuario`).

Para redirigir la salida a un archivo de log:

```bash
* * * * * /home/usuario/script.sh >> /home/usuario/cron.log 2>&1
```

`2>&1` redirige stderr a donde esté apuntando stdout (el archivo de log).

---

[Anterior: Funciones y Manejo de Errores](./tema_4.3_funciones.md) | [Siguiente: Módulo 5: Temas Avanzados y Experto](../modulo_5/tema_5.1_discos.md)
