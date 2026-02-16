# Tema 3.2: SSH y Acceso Remoto

## ¿Qué es SSH?

**SSH (Secure Shell)** es un protocolo que permite acceder a una computadora de forma remota y segura (cifrada). Es la herramienta fundamental para administrar servidores Linux.

## Cliente SSH

Para conectarte a otro equipo desde tu terminal:

```bash
ssh usuario@direccion_ip
# Ejemplo
ssh juan@192.168.1.50
```

La primera vez te pedirá confirmar la huella digital (fingerprint) del servidor. Escribe `yes`.

## Servidor SSH

Para que otros se conecten a tu equipo, necesitas tener instalado y corriendo el servidor SSH.

```bash
sudo apt install openssh-server
sudo systemctl status ssh       # Verificar que esté activo
```

## Autenticación con Llaves (Key-based Authentication)

Es más seguro y cómodo que usar contraseñas.

### 1. Generar par de llaves (en tu máquina local)

```bash
ssh-keygen -t rsa -b 4096
```

Esto crea una llave privada (`id_rsa`) y una pública (`id_rsa.pub`) en `~/.ssh/`.

### 2. Copiar la llave pública al servidor

```bash
ssh-copy-id usuario@direccion_ip
```

Te pedirá la contraseña del servidor una última vez.

### 3. Conectar sin contraseña

```bash
ssh usuario@direccion_ip
```

¡Entrarás directamente!

## Transferencia de Archivos (SCP)

SCP (Secure Copy) usa SSH para copiar archivos entre equipos.

```bash
# Copiar archivo local al servidor
scp archivo.txt usuario@ip:/ruta/destino

# Copiar archivo del servidor a local (el punto es el directorio actual)
scp usuario@ip:/ruta/remota/archivo.txt .

# Copiar directorio recursivamente
scp -r carpeta/ usuario@ip:/home/usuario/
```

---

[Anterior: Configuración de Red](./tema_3.1_config_red.md) | [Siguiente: Diagnóstico de Red](./tema_3.3_diagnostico.md)
