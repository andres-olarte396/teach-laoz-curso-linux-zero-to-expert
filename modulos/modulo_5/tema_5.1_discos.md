# Tema 5.1: Gestión de Discos y Sistemas de Archivos

## Identificación de Discos

En Linux, los discos se representan como archivos en `/dev`.

- **Discos SATA/SCSI/USB:** `/dev/sda`, `/dev/sdb`, etc.
  - Particiones: `/dev/sda1`, `/dev/sda2`.
- **Discos NVMe:** `/dev/nvme0n1`.
  - Particiones: `/dev/nvme0n1p1`.

Comando para listar discos y particiones:

```bash
sudo fdisk -l
sudo lsblk      # Visualización en árbol (muy útil)
```

## Particionamiento (`fdisk`)

`fdisk` es la herramienta clásica para crear, borrar y modificar particiones.

```bash
sudo fdisk /dev/sdb
```

- `m`: Ayuda.
- `n`: Nueva partición.
- `d`: Borrar partición.
- `w`: Escribir cambios y salir.
- `q`: Salir sin guardar.

## Formateo (Crear Sistema de Archivos)

Una vez creada la partición (ej: `/dev/sdb1`), necesitas darle formato. El estándar en Linux es **ext4**.

```bash
sudo mkfs.ext4 /dev/sdb1
```

Otros formatos: `mkfs.xfs`, `mkfs.vfat` (para compatibilidad con Windows/USB).

## Montaje (`mount`)

En Linux, los discos no aparecen con letras automáticas. Debes "montarlos" en un directorio.

1.  Crear punto de montaje:
    ```bash
    sudo mkdir /mnt/datos
    ```
2.  Montar la partición:
    ```bash
    sudo mount /dev/sdb1 /mnt/datos
    ```
3.  Desmontar:
    ```bash
    sudo umount /mnt/datos
    ```

## Montaje Permanente (`/etc/fstab`)

Para que el disco se monte automáticamente al reiniciar, debes editar `/etc/fstab`.

**¡ADVERTENCIA:** Un error aquí puede impedir que el sistema arranque. Haz una copia de seguridad antes.

Se recomienda usar el **UUID** del disco en lugar del nombre `/dev/sdb1` (porque el nombre puede cambiar si cambias cables).
Obtener UUID: `sudo blkid`.

Línea en fstab:

```
UUID=xxxx-xxxx-xxxx   /mnt/datos   ext4   defaults   0   2
```

---

[Anterior: Programación de Tareas con Cron](../modulo_4/tema_4.4_cron.md) | [Siguiente: Logs y Monitoreo del Sistema](./tema_5.2_logs.md)
