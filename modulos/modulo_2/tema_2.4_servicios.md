# Tema 2.4: Servicios y Systemd

## ¿Qué es Systemd?

`systemd` es el sistema de inicio (init system) por defecto en la mayoría de las distribuciones modernas de Linux. Es el primer proceso que se ejecuta al arrancar (PID 1) y es el responsable de iniciar todo lo demás.

## Gestión de Servicios (`systemctl`)

Un **servicio** (o daemon) es un programa que se ejecuta en segundo plano, esperando peticiones o realizando tareas programadas (ej: servidor web, base de datos, servicio SSH).

### Comprobar Estado

```bash
systemctl status ssh
```

- **Active: active (running)** -> Todo bien.
- **Active: inactive (dead)** -> El servicio está detenido.
- **Active: failed** -> Algo salió mal.

### Iniciar y Detener

```bash
sudo systemctl start apache2    # Iniciar servicio web
sudo systemctl stop apache2     # Detener servicio
sudo systemctl restart apache2  # Reiniciar (Stop + Start)
sudo systemctl reload apache2   # Recargar configuración sin detener servicio
```

### Habilitar y Deshabilitar (Arranque Automático)

Si quieres que un servicio se inicie automáticamente cuando enciendes la computadora:

```bash
sudo systemctl enable ssh       # Habilitar arranque
sudo systemctl disable ssh      # Deshabilitar arranque
```

### Logs de Systemd (`journalctl`)

Si un servicio falla, los logs no siempre están en `/var/log`. `systemd` tiene su propio registro centralizado llamado `journald`.

```bash
journalctl -u ssh               # Ver logs del servicio SSH
journalctl -xe                  # Ver errores recientes y explicaciones detalladas
journalctl -f                   # Ver logs en tiempo real (follow)
```

---

[Anterior: Gestión de Paquetes](./tema_2.3_paquetes.md) | [Siguiente: Módulo 3: Redes y Conectividad](../modulo_3/tema_3.1_config_red.md)
