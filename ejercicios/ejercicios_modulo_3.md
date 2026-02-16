# Ejercicios - Módulo 3: Redes y Conectividad

## Ejercicio 3.1: Configuración de Red

**Objetivo:** Entender y configurar interfaces de red.

1. Muestra todas las interfaces de red de tu sistema con `ip a`.
2. Identifica:
   - Tu dirección IP local
   - Tu máscara de red
   - Tu puerta de enlace (gateway) con `ip route`
3. Muestra los servidores DNS configurados consultando `/etc/resolv.conf`.
4. Realiza una consulta DNS manual:
   ```bash
   dig google.com
   nslookup google.com
   ```
5. Modifica temporalmente tu hostname con `hostnamectl set-hostname practica-linux`.
6. Verifica el cambio con `hostname`.

---

## Ejercicio 3.2: SSH y Acceso Remoto

**Objetivo:** Configurar y usar conexiones SSH seguras.

> Nota: Para este ejercicio necesitas dos máquinas Linux (pueden ser dos terminales WSL, dos VMs, o una VM y tu host).

1. Verifica que el servicio SSH está corriendo en la máquina destino.
2. Conéctate por SSH: `ssh usuario@ip_destino`.
3. Genera un par de claves SSH en tu máquina local:
   ```bash
   ssh-keygen -t ed25519 -C "practica-curso-linux"
   ```
4. Copia tu clave pública al servidor:
   ```bash
   ssh-copy-id usuario@ip_destino
   ```
5. Verifica que puedes conectarte sin contraseña.
6. Copia un archivo al servidor remoto con `scp`:
   ```bash
   scp archivo.txt usuario@ip_destino:/tmp/
   ```
7. Descarga un archivo del servidor a tu máquina local.

---

## Ejercicio 3.3: Diagnóstico de Red

**Objetivo:** Identificar y resolver problemas de conectividad.

1. Verifica conectividad con internet:
   ```bash
   ping -c 4 8.8.8.8
   ping -c 4 google.com
   ```
2. Si el primer ping funciona pero el segundo no, ¿cuál es el problema probable?
3. Traza la ruta hacia `google.com` con `traceroute`.
4. Muestra las conexiones activas y puertos en escucha:
   ```bash
   ss -tulnp
   ```
5. Descarga una página web con `curl` y guárdala:
   ```bash
   curl -o pagina.html https://example.com
   ```
6. Verifica los headers HTTP de un sitio:
   ```bash
   curl -I https://example.com
   ```
7. **Escenario de diagnóstico:** Si no puedes acceder a un sitio web, describe paso a paso cómo diagnosticarías el problema (escríbelo en un archivo `diagnostico.txt`).

---

## Ejercicio 3.4: Firewall Básico

**Objetivo:** Configurar reglas de firewall con UFW.

1. Verifica el estado del firewall: `sudo ufw status`.
2. Activa UFW (asegúrate de permitir SSH primero):
   ```bash
   sudo ufw allow ssh
   sudo ufw enable
   ```
3. Permite el tráfico HTTP (puerto 80) y HTTPS (puerto 443).
4. Bloquea todo el tráfico desde una IP específica:
   ```bash
   sudo ufw deny from 192.168.1.100
   ```
5. Lista todas las reglas numeradas: `sudo ufw status numbered`.
6. Elimina una regla por su número.
7. Verifica el estado final del firewall.

**Pregunta:** ¿Por qué es importante permitir SSH antes de activar el firewall en un servidor remoto?

---

[Volver al README](../README.md)
