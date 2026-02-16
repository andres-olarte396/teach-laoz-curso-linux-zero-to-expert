# Tema 3.3: Diagnóstico de Red

## Herramientas de Diagnóstico

Cuando la red falla, estas herramientas son tus mejores amigas.

### `ping`

Comprueba si otro equipo está "vivo" y mide el tiempo de respuesta.

```bash
ping google.com
ping 192.168.1.1
```

Presiona `Ctrl+C` para detenerlo (en Windows se detiene solo, en Linux no).

### `traceroute` (o `tracepath`)

Muestra la ruta (saltos) que siguen los paquetes hasta llegar al destino. Útil para ver dónde se corta la conexión.

```bash
traceroute google.com
```

### `netstat` y `ss`

Muestran las conexiones de red activas y los puertos abiertos. `ss` es la versión moderna y más rápida.

```bash
sudo ss -tuln
```

- `-t`: TCP.
- `-u`: UDP.
- `-l`: Listening (Escuchando/Puertos abiertos).
- `-n`: Numérico (Muestra IPs y puertos en número, no nombres).

### `curl` y `wget`

Herramientas para transferir datos desde o hacia un servidor. Son ideales para probar si un servidor web funciona o descargar archivos.

```bash
curl -I google.com            # Muestra solo los encabezados (headers) HTTP
wget https://archivo.iso      # Descarga un archivo
curl ifconfig.me              # Te dice tu IP pública
```

### `nslookup` y `dig`

Para consultar servidores DNS y resolver problemas de nombres de dominio.

```bash
nslookup google.com           # Resolución simple
dig google.com                # Información detallada
```

---

[Anterior: SSH y Acceso Remoto](./tema_3.2_ssh.md) | [Siguiente: Firewall Básico](./tema_3.4_firewall.md)
