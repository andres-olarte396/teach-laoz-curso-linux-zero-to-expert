# Tema 3.1: Configuración de Red

## Interfaces de Red

En Linux, las interfaces de red (tarjetas de red) tienen nombres como `eth0` (Ethernet 0), `wlan0` (Wireless LAN 0) o, en sistemas más nuevos con nomenclatura predecible, `enp3s0`.

### Ver Interfaces y Direcciones IP

#### Comando `ip` (Moderno)

Es el estándar actual.

```bash
ip addr show      # Muestra IPs y detalles de interfaces
ip link show      # Muestra estado de las interfaces (UP/DOWN)
```

#### Comando `ifconfig` (Antiguo)

Aún muy usado, pero requiere instalar `net-tools`.

```bash
sudo apt install net-tools
ifconfig
```

## Configuración de IP

### DHCP vs IP Estática

- **DHCP:** La IP se asigna automáticamente por el router.
- **Estática:** Configuras manualmente la IP, máscara, puerta de enlace y DNS.

### Configuración con Netplan (Ubuntu/Debian modernos)

Ubuntu utiliza **Netplan** para configurar redes. Los archivos de configuración están en `/etc/netplan/`. Son archivos YAML (¡cuidado con la identación!).

**Ejemplo de configuración (/etc/netplan/01-netcfg.yaml):**

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp3s0:
      dhcp4: no
      addresses:
        - 192.168.1.50/24
      gateway4: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
```

Para aplicar los cambios:

```bash
sudo netplan apply
```

### Gestión Gráfica/Terminal (NetworkManager)

Si usas una versión de escritorio o `nmtui` en servidor:

```bash
sudo nmtui      # Interfaz gráfica en terminal para configurar redes fácilmente
```

## DNS (Domain Name System)

El archivo `/etc/resolv.conf` tradicionalmente contiene los servidores DNS. Sin embargo, en sistemas modernos con `systemd-resolved`, este archivo suele ser un enlace simbólico y no se debe editar directamente.

Para ver el estado del DNS:

```bash
resolvectl status
```

---

[Anterior: Servicios y Systemd](../modulo_2/tema_2.4_servicios.md) | [Siguiente: SSH y Acceso Remoto](./tema_3.2_ssh.md)
