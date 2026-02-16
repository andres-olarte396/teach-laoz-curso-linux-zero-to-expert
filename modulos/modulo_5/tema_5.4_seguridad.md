# Tema 5.4: Seguridad y Hardening

## ¿Qué es Hardening?

Hardening (endurecimiento) es el proceso de asegurar un sistema reduciendo su superficie de ataque. Consiste en cerrar puertos innecesarios, deshabilitar servicios no usados y aplicar políticas estrictas.

## Fail2Ban

Es una herramienta esencial que monitorea los logs en busca de intentos de acceso fallidos (fuerza bruta) y banea temporalmente la IP del atacante usando el firewall.

### Instalación y Configuración

```bash
sudo apt install fail2ban
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
```

Edita `jail.local` para activar cárceles (jails) específicas, como `[sshd]`.

## SELinux y AppArmor

Son módulos de seguridad del kernel que implementan **MAC (Mandatory Access Control)**. Limitan lo que los programas pueden hacer, incluso si se ejecutan como root.

- **AppArmor (Ubuntu/Debian):** Funciona con perfiles por programa.
  ```bash
  sudo apparmor_status
  ```
- **SELinux (Red Hat/CentOS):** Más complejo y potente. Tiene tres modos: Enforcing (Bloquea), Permissive (Solo loguea) y Disabled.

## Auditoría y Buenas Prácticas

1.  **Principio de Menor Privilegio:** Nunca uses `root` para tareas diarias. Usa `sudo`.
2.  **Mantén el sistema actualizado:** `apt update && apt upgrade` frecuentemente.
3.  **Deshabilita el login de root por SSH:**
    En `/etc/ssh/sshd_config`: `PermitRootLogin no`.
4.  **Usa contraseñas fuertes o llaves SSH.**

---

[Anterior: Compilación de Software y Kernel](./tema_5.3_kernel.md) | [Siguiente: Virtualización y Contenedores](./tema_5.5_virtualizacion.md)
