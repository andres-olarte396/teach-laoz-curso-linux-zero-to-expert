# Tema 2.1: Gestión de Usuarios y Grupos Avanzada

## Usuarios y Grupos en Linux

Linux es un sistema multiusuario desde su concepción. Para gestionar el acceso y la seguridad, utiliza usuarios y grupos.

### Archivos de Configuración Clave

1.  `/etc/passwd`: Contiene la información de las cuentas de usuario.
    - Formato: `usuario:x:UID:GID:Comentario:Home:Shell`
2.  `/etc/shadow`: Contiene las contraseñas cifradas y la información de expiración. ¡Solo root puede leerlo!
3.  `/etc/group`: Define los grupos y sus miembros.

## Gestión de Usuarios

### Crear Usuarios (`useradd`)

Para añadir un nuevo usuario:

```bash
sudo useradd -m -s /bin/bash nuevoUsuario
```

- `-m`: Crea el directorio home (`/home/nuevoUsuario`).
- `-s`: Define la shell por defecto (usualmente `/bin/bash`).

### Establecer Contraseña (`passwd`)

Un usuario nuevo no tiene contraseña y no puede iniciar sesión hasta que se le asigne una.

```bash
sudo passwd nuevoUsuario
```

### Modificar Usuarios (`usermod`)

Para añadir un usuario a un grupo secundario (ej: `sudo`):

```bash
sudo usermod -aG sudo nuevoUsuario
```

- `-a`: Append (Añadir, no reemplazar).
- `-G`: Grupos secundarios.

### Eliminar Usuarios (`userdel`)

```bash
sudo userdel -r nuevoUsuario
```

- `-r`: Elimina también su directorio home y sus archivos de correo.

## Gestión de Grupos

### Crear y Borrar Grupos

```bash
sudo groupadd desarrolladores
sudo groupdel desarrolladores
```

### Administrar Miembros (`gpasswd`)

```bash
sudo gpasswd -a usuario desarrolladores  # Añadir usuario al grupo
sudo gpasswd -d usuario desarrolladores  # Eliminar usuario del grupo
```

## El comando `sudo`

`sudo` (SuperUser DO) permite a usuarios permitidos ejecutar comandos como si fueran `root` (o otro usuario).

- La configuración se encuentra en `/etc/sudoers`.
- **¡NUNCA edites este archivo directamente!** Usa el comando `visudo` para evitar errores de sintaxis que te bloqueen el acceso administrativo.

---

[Anterior: Módulo 1](../modulo_1/tema_1.4_redirecciones.md) | [Siguiente: Gestión de Procesos](./tema_2.2_procesos.md)
