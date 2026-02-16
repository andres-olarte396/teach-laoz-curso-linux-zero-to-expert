# Tema 3.4: Firewall Básico

## La Importancia del Firewall

Un firewall controla el tráfico de red entrante y saliente. En Linux, el firewall a nivel de kernel es `iptables` (o su sucesor `nftables`), pero configurarlo manualmente es complejo.

## UFW (Uncomplicated Firewall)

UFW es una interfaz simplificada para `iptables`, diseñada para ser fácil de usar. Viene preinstalada en Ubuntu.

### Estado del Firewall

```bash
sudo ufw status
# Output: Status: inactive (por defecto)
```

### Reglas Básicas

La regla de oro: **Denegar todo por defecto, permitir solo lo necesario.**

```bash
sudo ufw default deny incoming  # Denegar tráfico entrante
sudo ufw default allow outgoing # Permitir tráfico saliente
```

### Permitir SSH (¡Muy Importante!)

Si estás conectado por SSH y activas el firewall sin permitir SSH, **te quedarás fuera de tu servidor para siempre.**

```bash
sudo ufw allow ssh              # Permite el puerto 22
# O también:
sudo ufw allow 22/tcp
```

### Permitir Otros Servicios

```bash
sudo ufw allow http             # Puerto 80 (Web)
sudo ufw allow https            # Puerto 443 (Web Seguro)
sudo ufw allow 8080/tcp         # Puerto específico
```

### Activar el Firewall

Una vez configuradas las reglas:

```bash
sudo ufw enable
```

### Eliminar Reglas

```bash
sudo ufw status numbered        # Ver reglas con números
sudo ufw delete 2               # Borrar la regla número 2
```

---

[Anterior: Diagnóstico de Red](./tema_3.3_diagnostico.md) | [Siguiente: Módulo 4: Scripting y Automatización](../modulo_4/tema_4.1_bash_intro.md)
