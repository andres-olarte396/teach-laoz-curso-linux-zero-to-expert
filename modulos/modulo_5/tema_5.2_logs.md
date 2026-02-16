# Tema 5.2: Logs y Monitoreo del Sistema

## La Importancia de los Logs

Los logs (registros) son la bitácora del sistema. Si algo falla, la respuesta casi siempre está en un log.

Ubicación principal: `/var/log/`

### Archivos de Log Importantes

- `/var/log/syslog` (o `/var/log/messages`): Registro general del sistema. Aquí va casi todo.
- `/var/log/auth.log` (o `/var/log/secure`): Intentos de autenticación (SSH, sudo). Útil para ver si alguien intenta hackearte.
- `/var/log/kern.log`: Mensajes del kernel (hardware, drivers).
- `/var/log/dmesg`: Mensajes del arranque (boot).
- `/var/log/apache2/` (o nginx/): Logs del servidor web.

## Herramientas de Análisis

### `tail -f`

Monitorizar un archivo en tiempo real.

```bash
tail -f /var/log/syslog
```

### `journalctl` (Systemd)

Como vimos antes, es la herramienta centralizada para ver logs de servicios.

```bash
journalctl -p err   # Ver solo errores (priority error)
journalctl --since "1 hour ago"  # Ver logs de la última hora
```

## Rotación de Logs (`logrotate`)

Los logs pueden crecer indefinidamente y llenar el disco. `logrotate` es una utilidad que automáticamente:

1.  Renombra el log actual (ej: `syslog` a `syslog.1`).
2.  Comprime los antiguos (`syslog.2.gz`).
3.  Borra los más viejos después de un tiempo.

Su configuración está en `/etc/logrotate.conf`.

---

[Anterior: Gestión de Discos y Sistemas de Archivos](./tema_5.1_discos.md) | [Siguiente: Compilación de Software y Kernel](./tema_5.3_kernel.md)
