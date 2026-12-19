# Guía de Comandos Proxmox: Contenedores (`pct`) y VMs (`qm`)

> **Regla rápida:** `pct` es para Contenedores LXC y OCI (`100`, `101`, `103`, `104`, `105`). `qm` es para Máquinas Virtuales (`102 docker-vm`). Se ejecutan en `>_ Shell` de `pve`.

---

## 1. Inspección y estado
```bash
pct list                  # Lista todos los contenedores (ID, estado, nombre)
pct status 104            # Muestra si está 'running' o 'stopped'
pct config 104            # Muestra toda la configuración (RAM, IP, mp0, env OCI...)
pct df 103                # Espacio usado dentro del disco del contenedor
```

## 2. Encender, apagar y reiniciar
```bash
pct start 104             # Arrancar
pct shutdown 104          # Apagado limpio (usar siempre por defecto)
pct reboot 104            # Reinicio limpio
pct stop 104              # Apagado forzoso (solo si se quedó colgado)
```

## 3. Entrar dentro o ejecutar comandos desde fuera
```bash
pct enter 103                                  # Entrar a consola interactiva como root ('exit' para salir)
pct exec 103 -- apt update && apt upgrade -y   # Ejecutar comando puntual sin entrar
pct exec 104 -- sh                             # Entrar en imágenes OCI Alpine mínimas sin bash
pct exec 104 -- netstat -tulpn                 # Ver puertos abiertos en Alpine OCI (o 'ss -tulpn' en Debian)
```

## 4. Modificar recursos, arranque y volúmenes (`set` / `resize`)
```bash
pct set 104 -memory 512 -swap 256      # Cambiar RAM y Swap (se puede subir en caliente)
pct set 105 -cores 2                   # Cambiar núcleos de CPU
pct set 105 -hostname minecraft        # Cambiar hostname
pct set 104 -onboot 1                  # Activar 'Start at boot' (0 = desactivar)

# Montar carpeta de Proxmox dentro del contenedor (equivalente a volumes en Docker)
# En LXC no privilegiados: chown -R 100000:100000 /srv/carpeta (100000 + UID interno)
pct set 104 -mp0 /srv/adguard/conf,mp=/opt/adguardhome/conf
pct set 103 -mp0 /datos-zfs/fotos,mp=/mnt/fotos,ro=1   # ',ro=1' para solo lectura

# Desconectar un Bind Mount (NO borra los archivos reales en /srv)
pct set 104 -delete mp0

# Ampliar el disco del contenedor sin perder datos (+5 GB)
pct resize 103 rootfs +5G
```
> **Nota:** Cambios de red o nuevos `-mp0` sobre un contenedor encendido suelen requerir `pct reboot <ID>`.

## 5. Snapshots (antes de cambios arriesgados) y Backups manuales
```bash
pct listsnapshot 103                      # Listar snapshots
pct snapshot 103 antes_de_tocar           # Foto instantánea
pct rollback 103 antes_de_tocar           # Volver al instante de la foto
pct delsnapshot 103 antes_de_tocar        # Borrar snapshot cuando ya no haga falta

# Backup manual comprimido en 'local'
vzdump 105 --storage local --mode snapshot --compress zstd
```

## 6. Clonar, mover de disco y eliminar
```bash
pct clone 103 199 --hostname dev-pruebas  # Clonar contenedor para experimentos
pct move-volume 103 rootfs datos-zfs      # Mover disco a otro almacenamiento (con CT apagado)
pct destroy 100                           # Eliminar contenedor apagado (¡irreversible!)
```

## 7. Equivalentes rápidos para VMs (`102 docker-vm`) con `qm`
```bash
qm list                                   # Lista todas las VMs
qm start 102                              # Arrancar VM
qm shutdown 102                           # Apagado limpio (usa qemu-guest-agent)
qm config 102                             # Ver hardware virtual (discos, RAM, CPU, red)
qm snapshot 102 antes_de_tocar            # Snapshot completo de la VM
qm rollback 102 antes_de_tocar            # Restaurar snapshot
qm set 102 -scsi1 /dev/disk/by-id/DISCO   # Disk Passthrough en hardware real
```