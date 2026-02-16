# Tema 2.2: Gestión de Procesos

## ¿Qué es un Proceso?

Un proceso es simplemente una instancia de un programa en ejecución. Cada proceso tiene un identificador único llamado **PID (Process ID)**.

## Visualizando Procesos

### `ps` (Process Status)

Muestra una instantánea de los procesos actuales.

```bash
ps          # Muestra procesos de tu sesión actual
ps aux      # Muestra TODOS los procesos del sistema
```

- `a`: Todos los usuarios.
- `u`: Muestra el usuario dueño del proceso.
- `x`: Muestra procesos que no están asociados a una terminal (daemons).

### `top` y `htop`

Muestran los procesos en tiempo real, ordenados por consumo de CPU o memoria.

- `top`: Viene instalado por defecto.
- `htop`: Más moderno y visual (puede requerir instalación: `sudo apt install htop`).

## Control de Procesos

### Segundo Plano (Background)

Si ejecutas un comando que tarda mucho y bloquea tu terminal, puedes enviarlo al fondo añadiendo `&` al final.

```bash
sleep 1000 &
```

### `jobs`, `fg` y `bg`

- `jobs`: Lista los trabajos en segundo plano de tu sesión.
- `fg %1`: Trae el trabajo número 1 al primer plano (foreground).
- `bg %1`: Reanuda el trabajo número 1 en segundo plano (si estaba detenido con `Ctrl+Z`).

## Finalizar Procesos (`kill`)

A veces un programa se congela y necesitas detenerlo a la fuerza.

```bash
kill PID        # Envía la señal SIGTERM (petición amable de terminar)
kill -9 PID     # Envía la señal SIGKILL (forzar terminación inmediata)
killall firefox # Mata todos los procesos llamados "firefox"
```

## Prioridad de Procesos (`nice` y `renice`)

Los procesos tienen una prioridad (niceness) que va de -20 (máxima prioridad) a 19 (mínima). Por defecto es 0.

```bash
nice -n 10 comando     # Inicia un comando con baja prioridad
sudo renice -n -5 PID  # Cambia la prioridad de un proceso existente (requiere root para aumentar prioridad)
```

---

[Anterior: Gestión de Usuarios](./tema_2.1_usuarios.md) | [Siguiente: Gestión de Paquetes](./tema_2.3_paquetes.md)
