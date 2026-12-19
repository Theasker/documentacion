# Guía detallada: Btrfs + Snapper + GRUB (tu sistema)

> Objetivo: que entiendas **qué tienes instalado**, **cómo funciona**, **cómo se crean los snapshots** y **cómo recuperar el sistema** si un día algo sale mal.  
> Está escrita con los datos reales de tu equipo (`theasker-pc`, Arch, kernel `6.18.68-2-lts`, fecha de esta guía: 2026-12-20).

---

## 0) Resumen ejecutivo (léelo primero)

- Tu sistema **ya tiene snapshots funcionando**.
- Cada vez que actualizas/instalas con `pacman`, `snap-pac` crea un par **pre/post** automático.
- Además hay snapshots **timeline** (horarios/diarios/semanales/mensuales) creados por `snapper`.
- Los snapshots son del **sistema raíz (`/`)**, NO de `/home` (porque `/home` es otro disco/subvolumen sin configurar en snapper).
- Puedes deshacer una actualización rota con `snapper undochange` (lo más seguro si el sistema arranca).
- Si no arranca, puedes entrar a un snapshot desde el menú de GRUB (grub-btrfs) y luego hacer un rollback.
- **Importante**: acabo de dejar `grub-btrfsd` activo. Faltaba el paquete `inotify-tools` (dependencia necesaria para el demonio) y por eso fallaba; se instaló y el servicio quedó `active (running)`. Esta instalación generó los snapshots `7746` (pre) y `7747` (post) como ejemplo real.

---

## 1) Mapa real de tu sistema (lo más importante para no liarte)

### 1.1 Discos y puntos de montaje

Salida real (resumen de `lsblk -f` / `fstab`):

| Dispositivo | FS | UUID | Montaje | Notas |
|---|---|---|---|---|
| `nvme0n1p2` | vfat | `2D1D-B71C` | `/boot/efi` | Partición EFI |
| `nvme0n1p3` | btrfs | `4d241f51-a1cc-46de-af8f-583d5c970eae` | `/`, `/var/cache`, `/var/log`, `/.snapshots` | **Sistema** (con subvolúmenes) |
| `nvme0n1p4` | btrfs | `8f31e2cd-6f66-439f-aeef-3109f86aa292` | `/home` | **Home** (Btrfs aparte, SIN snapper) |
| `sda3` | btrfs | `0d475404-...` | `/mnt/datos1` | Datos |
| `sdb1` | ext4 | `01c1dfe1-...` | `/mnt/datos2` | Datos |
| `sdd1` | ext4 | `260af836-...` | `/mnt/datos3` | Datos |
| `sdb2` | swap | `d627940a-...` | swap | Swap |

### 1.2 Subvolúmenes Btrfs del sistema (la clave)

Tu `/etc/fstab` monta el Btrfs del sistema así:

```fstab
UUID=4d241f51-a1cc-46de-af8f-583d5c970eae /              btrfs   subvol=/@,noatime,compress=zstd 0 0
UUID=4d241f51-a1cc-46de-af8f-583d5c970eae /var/cache     btrfs   subvol=/@cache,noatime,compress=zstd 0 0
UUID=4d241f51-a1cc-46de-af8f-583d5c970eae /var/log       btrfs   subvol=/@log,noatime,compress=zstd 0 0
UUID=4d241f51-a1cc-46de-af8f-583d5c970eae /.snapshots    btrfs   subvol=/@snapshots,noatime,compress=zstd 0 0
UUID=8f31e2cd-6f66-439f-aeef-3109f86aa292 /home          btrfs   noatime,compress=zstd 0 0
```

Qué significa cada uno:

- `@` → es **tu sistema raíz** (`/`). Esto es lo que snapper “fotografía”.
- `@cache` → `/var/cache` (caché de pacman, etc.). **No** entra en snapshots de raíz. Bueno: no hincha snapshots y la caché de pacman sobrevive a rollbacks.
- `@log` → `/var/log`. **No** entra en snapshots. Bueno: no pierdes logs al volver atrás.
- `@snapshots` → `/.snapshots`. Aquí snapper guarda los snapshots. Está **fuera** de `@` para que los snapshots no se capturen a sí mismos (regla de oro).
- `/home` es **otro Btrfs distinto** (otra partición). No lo gestiona esta config de snapper.

> Idea clave: un snapshot de `@` devuelve el sistema a un estado anterior, pero **no toca** `/home`, `/var/log` ni `/var/cache` porque son subvolúmenes/montajes separados.

### 1.3 Layout de subvolúmenes (lista real)

`sudo btrfs subvolume list -t /` (resumen relevante):

- `256  @`
- `257  @cache`
- `258  @log`
- `263  @snapshots`
- `5248 @snapshots/4941/snapshot` ... hasta `8033 @snapshots/7747/snapshot` (y los que se creen)

El subvolumen por defecto es el ID `5` (top-level): `btrfs subvolume get-default /` → `ID 5 (FS_TREE)`.  
Esto es un layout válido tipo Arch (se arranca por `subvol=/@` desde fstab). **Implicación**: el rollback “a mano” se hace reemplazando `@` por un snapshot (lo explico en recuperación). No es un problema, solo hay que saberlo.

### 1.4 Espacio actual (para que vigiles)

`btrfs filesystem usage /` (momento de la guía):
- Tamaño: 150 GiB, usado: ~94 GiB, libre estimado: ~52 GiB (ok).
- `/home` está al 83% (16 GiB libres): vigílalo (no afecta a los snapshots de root, pero es poco margen).

---

## 2) ¿Qué es cada pieza? (conceptos, sin humo)

### 2.1 Btrfs (el sistema de ficheros)
Btrfs es un sistema de ficheros “copy-on-write” (COW). En vez de sobrescribir datos, escribe cambios nuevos y actualiza referencias. Eso permite:
- **Subvolúmenes**: como “carpetas especiales” que se montan aparte (`@`, `@home`, etc.).
- **Snapshots**: una “foto” de un subvolumen en un instante. Se crea casi instantánea y al principio casi no ocupa espacio (comparte datos con el original). Solo ocupa más cuando el original cambia (COW).
- **Compresión**: tú usas `compress=zstd`.
- **Checksums/scrub**: puede verificar integridad de datos.

### 2.2 Snapshot (la “foto”)
Un snapshot es un subvolumen que nace como copia del estado de otro. 
- **Barato**: crear uno es casi instantáneo.
- **No es una copia completa** al crearlo: comparte bloques. Crece a medida que difiere del original.
- **De solo lectura o lectura/escritura**: snapper crea snapshots read-only por defecto en muchas configs (los de snapper se pueden montar/leer; el rollback se hace restaurando/“promocionando” uno).

### 2.3 Snapper (el gestor de snapshots)
Snapper automatiza crear, listar, comparar y borrar snapshots. Maneja “configs” (tú tienes una: `root`).
- **timeline**: snapshots periódicos (hora/día/semana/mes).
- **pre/post**: par alrededor de una operación (antes/después de `pacman`). Ideal para actualizaciones.
- **cleanup**: borra snapshots viejos según reglas (para no llenar el disco).

### 2.4 snap-pac (el gancho con pacman)
`snap-pac` instala hooks de pacman (`/usr/share/libalpm/hooks/`):
- `05-snap-pac-pre.hook` (pre)
- `zz-snap-pac-post.hook` (post)
- `10-snap-pac-removal.hook` (para eliminaciones)

Así, cada `pacman -S/-Syu/-R...` dispara un snapshot pre/post automáticamente. **Esto ya te funciona** (lo ves en tu lista).

### 2.5 grub-btrfs + grub-btrfsd
- `grub-btrfs` añade a GRUB un submenú con tus snapshots (lee `/.snapshots` y genera `/boot/grub/grub-btrfs.cfg`).
- `grub-btrfsd` es un demonio que **regenera** ese menú automáticamente cuando cambian los snapshots (vigila `/.snapshots` con inotify).
- **Estado actual**: `grub-btrfsd.service` habilitado y `active (running)`. Requiere `inotify-tools` (ya instalado).

> Sin `grub-btrfsd` (o sin regenerar grub a mano), el menú de GRUB se queda con la lista vieja de snapshots.

---

## 3) Tu configuración real de snapper (explicada)

Config: `/etc/snapper/configs/root` (la única). Registrada en `/etc/conf.d/snapper` con `SNAPPER_CONFIGS="root"`.

```ini
SUBVOLUME="/"            # qué se fotografía: la raíz (el subvolumen @ montado en /)
FSTYPE="btrfs"
SPACE_LIMIT="0.5"        # los snapshots pueden usar como máximo ~50% del FS
FREE_LIMIT="0.2"         # intenta dejar ~20% libre
ALLOW_USERS="theasker"   # tu usuario puede usar snapper (según permisos/ACL)
SYNC_ACL="no"
BACKGROUND_COMPARISON="yes"  # compara pre/post en segundo plano

# Limpieza por número (snapshots pre/post de pacman, "number")
NUMBER_CLEANUP="yes"
NUMBER_MIN_AGE="1800"       # no borres nada con menos de 30 min
NUMBER_LIMIT="5"            # conserva hasta 5 pares/numerados relevantes
NUMBER_LIMIT_IMPORTANT="2"

# Snapshots automáticos por tiempo ("timeline")
TIMELINE_CREATE="yes"
TIMELINE_CLEANUP="yes"
TIMELINE_MIN_AGE="1800"
TIMELINE_LIMIT_HOURLY="2"   # 2 horarias
TIMELINE_LIMIT_DAILY="3"    # 3 diarias
TIMELINE_LIMIT_WEEKLY="1"   # 1 semanal
TIMELINE_LIMIT_MONTHLY="2"  # 2 mensuales
TIMELINE_LIMIT_QUARTERLY="0"
TIMELINE_LIMIT_YEARLY="0"

# Limpieza de pares pre/post vacíos (si no hubo cambios)
EMPTY_PRE_POST_CLEANUP="yes"
EMPTY_PRE_POST_MIN_AGE="1800"
```

### Qué significa esto en la práctica
- Tendrás siempre unas pocas “fotos” recientes por hora/día/semana/mes.
- Tendrás unos pocos pre/post de actualizaciones recientes.
- Cuando pase el límite, `snapper-cleanup.timer` borra los más viejos (no lo hace a mano salvo que lo fuerces).
- `SPACE_LIMIT/FREE_LIMIT` protegen de llenar el disco por snapshots.

### Servicios/timers (estado real)
- `snapper-timeline.timer` → **enabled** (crea snapshots timeline).
- `snapper-cleanup.timer` → **enabled** (limpia).
- `grub-btrfsd.service` → **enabled y active** (regenera menú GRUB al cambiar `/.snapshots`).
- `snapperd.service` → static (lo activa snapper cuando hace falta).

Comprobar:
```bash
systemctl list-timers | grep snapper
systemctl status grub-btrfsd.service
```

---

## 4) Cómo se ven tus snapshots (ejemplo real)

`sudo snapper -c root list` (tu sistema, real):

```
   # │ Tipo   │ Fecha                    │ Descripción                                 │ Limpieza
─────┼────────┼──────────────────────────┼─────────────────────────────────────────────┼─────────
   0 │ single │                          │ current                                     │
4941 │ single │ dom 16 ago 2026 16:45:04 │ before-xorg-dummy-migration                 │ pre
6522 │ single │ dom 01 nov 2026 11:00:00 │ timeline                                    │ timeline
...
7724 │ pre    │ sáb 19 dic 2026 17:58:21 │ pacman -S -y -u --config /etc/pacman.conf --│ number
7725 │ post   │ sáb 19 dic 2026 17:58:24 │ crow-translate gdb gdb-common ...           │ number
7730 │ pre    │ sáb 19 dic 2026 19:07:05 │ pacman -S nmap                              │ number
7731 │ post   │ sáb 19 dic 2026 19:07:06 │ nmap                                        │ number
7742 │ pre    │ sáb 19 dic 2026 23:40:21 │ pacman -S labwc                             │ number
7743 │ post   │ sáb 19 dic 2026 23:40:22 │ labwc libliftoff libsfdo ...                │ number
7746 │ pre    │ dom 20 dic 2026 00:16:54 │ pacman -S --noconfirm --needed inotify-tools│ number
7747 │ post   │ dom 20 dic 2026 00:16:54 │ inotify-tools                               │ number
```

Cómo leerlo:
- `0` = el estado **actual** del sistema (no es un snapshot guardado, es “ahora”).
- `single` = foto suelta (timeline o manual).
- `pre/post` = par de una transacción. El `pre` es el estado ANTES de pacman; el `post`, DESPUÉS.
- La columna descripción en post suele listar paquetes afectados.
- `cleanup` indica qué política lo borrará (`timeline`/`number`).

Cada snapshot vive en `/.snapshots/<N>/` y tiene un `info.xml` y un `snapshot/` (el contenido). Ejemplo real (`/.snapshots/7738/info.xml`):

```xml
<snapshot>
  <type>single</type>
  <num>7738</num>
  <date>2026-12-19 21:00:00</date>
  <description>timeline</description>
  <cleanup>timeline</cleanup>
</snapshot>
```

---

## 5) Operaciones del día a día (con ejemplos de TU sistema)

> Nota: `snapper` puede necesitar `sudo` para ver/modificar la config de root (tú permites `ALLOW_USERS="theasker"`, pero ante la duda usa sudo).

### 5.1 Listar snapshots
```bash
sudo snapper -c root list
# versión compacta con columnas útiles
sudo snapper -c root list --columns number,type,date,description,cleanup
```

### 5.2 Ver qué cambió en una actualización (el más útil)
Ejemplo real: la instalación de `labwc` (pre 7742, post 7743):

```bash
# qué ficheros cambiaron entre antes y después
sudo snapper -c root status 7742..7743

# ver el diff de un archivo concreto
sudo snapper -c root diff 7742..7743 /etc/algún/archivo

# comparar "antes de labwc" contra el estado ACTUAL
sudo snapper -c root status 7742..0
```

Códigos de `status` (importantes):
- `+` añadido, `-` borrado, `c` contenido modificado, `t` tipo cambiado, `p` permisos, `u` usuario, `g` grupo, `x` atributos extendidos.

### 5.3 Deshacer cambios (la forma segura, si el sistema arranca)

#### A) Deshacer una transacción completa (revertir una actualización)
```bash
# revierte los cambios del rango pre..post (deja el sistema como antes de esa actualización)
sudo snapper -c root undochange 7742..7743
```
Esto deshace lo que cambió entre 7742 y 7743. Úsalo cuando una actualización concreta rompió algo.

#### B) Restaurar un archivo concreto desde un snapshot
```bash
# traer /etc/pacman.conf como estaba en el snapshot 7742 al estado actual
sudo snapper -c root undochange 7742..0 /etc/pacman.conf

# también puedes copiar a mano desde el snapshot (es solo un directorio)
sudo cp /.snapshots/7742/snapshot/etc/pacman.conf /etc/pacman.conf
```

> Consejo: para “me cargué un config”, copiar el archivo concreto desde `/.snapshots/<N>/snapshot/...` es lo más simple y transparente.

### 5.4 Crear un snapshot manual (antes de algo arriesgado)

```bash
# snapshot simple (single)
sudo snapper -c root create --description "antes-de-tocar-grub"

# par pre/post manual (recomendado si vas a hacer un cambio delicado)
sudo snapper -c root create -t pre -p --description "antes-de-cambiar-driver-nvidia"
# (apunta el número que imprime, por ejemplo 8001)
# ... haces el cambio ...
sudo snapper -c root create -t post --pre-number 8001 --description "despues-de-cambiar-driver-nvidia"
```

`-p` imprime el número del snapshot (útil para capturarlo). También puedes marcarlo importante:
```bash
sudo snapper -c root create --description "punto estable" --userdata "important=yes"
```

### 5.5 Borrar snapshots
```bash
sudo snapper -c root delete 7724-7725        # borra un rango (un par pre/post)
sudo snapper -c root delete 6522 7222          # borra varios
```
Normalmente **no hace falta**: lo hace el cleanup. Borra manualmente solo si necesitas espacio y sabes lo que haces.

### 5.6 Ver diferencias de un paquete/archivo mirando el snapshot directamente
Los snapshots son accesibles como directorios:
```bash
ls /.snapshots/7742/snapshot/etc/
diff <(cat /.snapshots/7742/snapshot/etc/fstab) <(cat /etc/fstab)
```
Esto es útil para “curiosear” sin usar comandos de snapper.

### 5.7 Ayuda rápida
```bash
snapper --help
snapper help list
snapper help undochange
man snapper
man snap-pac
```

---

## 6) Recuperación ante desastres (de menos a más grave)

> Regla de oro: **identifica primero el último snapshot bueno**. Casi siempre será el `pre` de la última actualización que funcionó.

Para localizarlo:
```bash
sudo snapper -c root list
# busca el último par pre/post problemático y quédate con el número PRE anterior al problema
```

### Escenario A — “Actualicé y algo va mal, pero el sistema arranca y tengo consola”

Este es el 90% de los casos. **No necesitas rollback completo.**

1. Mira qué se rompió:
   ```bash
   sudo snapper -c root list
   sudo snapper -c root status 7742..7743   # ejemplo: la actualización de labwc
   ```
2. Opción A1 — deshacer toda esa transacción:
   ```bash
   sudo snapper -c root undochange 7742..7743
   ```
3. Opción A2 — deshacer solo un paquete (a veces más limpio):
   ```bash
   # reinstala la versión anterior desde caché (sobrevive porque /var/cache es @cache, fuera del snapshot)
   ls /var/cache/pacman/pkg/ | grep nombre-paquete
   sudo pacman -U /var/cache/pacman/pkg/nombre-paquete-version.pkg.tar.zst
   ```
4. Opción A3 — restaurar solo un archivo de config:
   ```bash
   sudo cp /.snapshots/7742/snapshot/etc/X11/xorg.conf /etc/X11/xorg.conf
   ```
5. Reinicia el servicio afectado o reinicia.

### Escenario B — “No arranca bien el sistema gráfico / algo falla al boot, pero GRUB carga”

Aquí usas el menú de snapshots de GRUB (grub-btrfs).

1. En GRUB, entra en el submenú **“Arch Linux snapshots”** (o el nombre que genere grub-btrfs).
2. Elige un snapshot **pre** de antes del problema (por ejemplo el 7742 “antes de labwc”). Los más nuevos salen primero.
3. Arrancarás en un snapshot **de solo lectura** (modo “rescate”). El sistema puede verse raro (algunos servicios fallan por ser ro), pero te da una consola/utilidades.
4. Desde ahí, haz el rollback definitivo (ver Escenario C, opción C2 o C3). **No te quedes viviendo en el snapshot booteado**: es para rescatar.

> Si el submenú no aparece o está desactualizado: era porque `grub-btrfsd` estaba caído (faltaba `inotify-tools`). Ya está arreglado. Para refrescar a mano: `sudo grub-mkconfig -o /boot/grub/grub.cfg`.

### Escenario C — “Quiero volver el sistema entero a un snapshot anterior” (rollback real)

Hay dos formas. Con tu layout (`subvol=/@` montado por fstab, default subvol = 5) la **más segura y transparente** es la C1.

#### C1. Rollback manual desde un live USB (RECOMENDADO, el más seguro)

Úsalo si el sistema no arranca o si quieres hacerlo con calma.

1. Arranca con un USB live de Arch/Manjaro.
2. Identifica la partición btrfs del sistema: `lsblk -f` (en tu caso será la nvme con UUID `4d241f51-...`, normalmente `/dev/nvme0n1p3`).
3. Monta el **tope** del Btrfs (subvolid=5), NO `@`:
   ```bash
   sudo mount -o subvolid=5 /dev/nvme0n1p3 /mnt
   ls /mnt
   # debes ver: @  @cache  @log  @snapshots  ...
   ```
4. (Opcional pero muy recomendable) guarda el `@` roto por si necesitas rescatar algo:
   ```bash
   sudo mv /mnt/@ /mnt/@.broken-$(date +%F)
   ```
5. Crea un snapshot de lectura-escritura del punto bueno como el nuevo `@`:
   ```bash
   # ejemplo: volver al snapshot 7742 (pre de labwc)
   sudo btrfs subvolume snapshot /mnt/@snapshots/7742/snapshot /mnt/@
   ```
6. Verifica:
   ```bash
   sudo btrfs subvolume list /mnt | head
   ls /mnt/@/etc
   ```
7. Desmonta y reinicia:
   ```bash
   sudo umount /mnt
   reboot
   ```
8. Ya arrancado en el sistema recuperado, regenera GRUB:
   ```bash
   sudo grub-mkconfig -o /boot/grub/grub.cfg
   ```

Por qué es seguro: no borras nada (el roto queda como `@.broken-...`), el nombre sigue siendo `@` así que tu fstab no cambia, y es reversible.

#### C2. Rollback con `snapper rollback` (desde un snapshot booteado)

Snapper soporta el layout Arch, pero tienes que entenderlo:
```bash
# 1. bootea desde el snapshot bueno en GRUB (modo lectura)
# 2. comprueba cuál es
sudo snapper -c root list
# 3. ejecuta rollback indicando el número bueno
sudo snapper --ambit classic rollback 7742
# 4. reinicia INMEDIATAMENTE (no hagas más cambios)
sudo reboot
```
- `--ambit classic` es el modo adecuado para este layout.
- Tras reiniciar, bootearás en el snapshot “promocionado”.
- Lee `man snapper` sección rollback antes de usarlo la primera vez. Si dudas, usa C1.

#### C3. Rollback manual desde el propio sistema (si arrancó pero quieres volver atrás)

Puedes hacerlo montando el top-level sin live USB, **pero es delicado** (estás moviendo el `/` vivo). Solo si sabes lo que haces:
```bash
sudo mount -o subvolid=5 /dev/nvme0n1p3 /mnt
sudo mv /mnt/@ /mnt/@.broken
sudo btrfs subvolume snapshot /mnt/@snapshots/7742/snapshot /mnt/@
sudo umount /mnt
sudo reboot
```
Riesgo: si algo sale mal a mitad, el sistema queda inconsistente. Prefiere C1.

### Escenario D — “Catástrofe: no carga ni GRUB / disco da problemas / quiero reconstruir”

1. Arranca live USB.
2. Monta top-level (como C1) y recupera `@` desde un snapshot.
3. Si hace falta reinstalar GRUB (UEFI, como tu sistema):
   ```bash
   sudo mount -o subvol=@ /dev/nvme0n1p3 /mnt
   sudo mount -o subvol=@log /dev/nvme0n1p3 /mnt/var/log
   sudo mount -o subvol=@cache /dev/nvme0n1p3 /mnt/var/cache
   sudo mount /dev/nvme0n1p2 /mnt/boot/efi
   for i in dev proc sys run; do sudo mount --bind /$i /mnt/$i; done
   sudo chroot /mnt
   grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=GRUB
   grub-mkconfig -o /boot/grub/grub.cfg
   exit
   sudo umount -R /mnt
   reboot
   ```
4. Si el filesystem tiene errores: `sudo btrfs check /dev/nvme0n1p3` (¡solo con el FS desmontado; `btrfs check --repair` es último recurso, lee el man antes).

### Escenario E — “Borré / rompí algo en mi HOME”

Los snapshots de root **NO** cubren `/home` (es otra partición, `nvme0n1p4`, sin config de snapper). 
- Recuperación: desde tu backup externo (el que tengas). 
- Si quieres protección: crea una config snapper para home (ver sección 8).

---

## 7) Mantenimiento y comprobaciones

### 7.1 Ver estado de timers y servicios
```bash
systemctl list-timers | grep snapper
systemctl status snapper-timeline.timer
systemctl status snapper-cleanup.timer
systemctl status grub-btrfsd.service
```

### 7.2 Espacio Btrfs (vigila esto)
```bash
sudo btrfs filesystem usage /
sudo btrfs filesystem df /
df -h /
```
Si te quedas corto de espacio, Btrfs sufre. Limpia snapshots viejos o sube límites con cuidado.

### 7.3 Scrub (verificar integridad de datos)
```bash
# ejecuta scrub (lee todo y verifica checksums); puede tardar
sudo btrfs scrub start -Bd /
# ver estado
sudo btrfs scrub status /
# ver errores de dispositivo
sudo btrfs device stats /
```
Recomendable de vez en cuando. Tienes `btrfs-scrub@.timer` deshabilitado; si quieres automatizarlo, habilítalo para la unidad correcta (confirma el nombre de la unidad con `systemctl list-unit-files | grep scrub`).

### 7.4 Balance (normalmente NO hace falta)
```bash
# solo si hay mucho "Device unallocated" raro o problemas de espacio; NO hacerlo por rutina
sudo btrfs balance start -dusage=50 -musage=50 /
```
No lo hagas a ciegas ni con disco casi lleno.

### 7.5 Forzar limpieza de snapshots ahora
```bash
sudo snapper -c root cleanup number
sudo snapper -c root cleanup timeline
```

### 7.6 Ver qué snapshots ocuparían (comparación)
```bash
# snapper puede mostrar uso aproximado (requiere quota habilitada en btrfs para ser exacto)
sudo btrfs qgroup show / 2>/dev/null | head
```
(La quota no está necesariamente activa; no la actives a ciegas en sistemas grandes porque tiene coste de rendimiento.)

---

## 8) Tareas opcionales (mejoras que puedes querer)

### 8.1 (YA HECHO) Habilitar grub-btrfsd
Estaba deshabilitado y además fallaba por faltar `inotify-tools`. Se instaló `inotify-tools` y se dejó así:
```bash
sudo pacman -S --needed inotify-tools
sudo systemctl enable --now grub-btrfsd.service
```
Estado actual: **active (running)**, vigilando `/.snapshots`.

### 8.2 Añadir protección a `/home` (NO configurado hoy)
`/home` es Btrfs (`nvme0n1p4`) pero no tiene config de snapper. Si quieres snapshots de home:

```bash
# crear config para /home
sudo snapper -c home create-config /home

# revisar/ajustar /etc/snapper/configs/home (retención más laxa para no llenar disco)
# añadir "home" a /etc/conf.d/snapper -> SNAPPER_CONFIGS="root home"

sudo systemctl enable --now snapper-timeline.timer snapper-cleanup.timer
```
**Piénsalo antes**: `/home` ya está al 83%. Snapshots de home consumen espacio al cambiar archivos grandes (descargas, VMs, etc.). Quizá prefieras snapshots solo de `~/.config` (otro subvolumen) o backups externos para home.

### 8.3 Marcar actualizaciones de kernel como importantes
En `/etc/snap-pac.ini` puedes descomentar:
```ini
[root]
important_packages = ["linux", "linux-lts"]
```
Así los snapshots de actualizaciones de kernel quedan marcados como importantes (otra retención).

### 8.4 Regenerar menú GRUB manualmente (cuando quieras)
```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
# o forzar regeneración del cfg de btrfs:
sudo /etc/grub.d/41_snapshots-btrfs > /tmp/grub-btrfs.cfg.test   # prueba
```

---

## 9) Cómo se instaló / cómo replicarlo (referencia)

Esto es referencia por si reinstalas el sistema algún día. **No ejecutes esto tal cual si ya lo tienes (ya lo tienes).**

### 9.1 Layout Btrfs típico (instalación)
```bash
# (desde live) crear subvolúmenes sobre la partición btrfs montada en /mnt
btrfs subvolume create /mnt/@
btrfs subvolume create /mnt/@cache
btrfs subvolume create /mnt/@log
btrfs subvolume create /mnt/@snapshots

# montar con subvol=...
mount -o subvol=@,compress=zstd,noatime /dev/nvme0n1p3 /mnt
mkdir -p /mnt/{boot/efi,home,var/cache,var/log,.snapshots}
mount -o subvol=@cache,compress=zstd,noatime /dev/nvme0n1p3 /mnt/var/cache
mount -o subvol=@log,compress=zstd,noatime /dev/nvme0n1p3 /mnt/var/log
mount -o subvol=@snapshots,compress=zstd,noatime /dev/nvme0n1p3 /mnt/.snapshots
```

### 9.2 Instalar herramientas (Arch)
```bash
sudo pacman -S snapper snap-pac grub-btrfs inotify-tools
# opcional GUI:
sudo pacman -S btrfs-assistant
```

### 9.3 Crear config snapper para root
```bash
sudo umount /.snapshots          # si existe como montaje
sudo rm -r /.snapshots
sudo snapper -c root create-config /
sudo btrfs subvolume delete /.snapshots   # snapper crea un subvol; lo reemplazamos por el nuestro
sudo mkdir /.snapshots
sudo mount -a                    # remonta el @snapshots de fstab
sudo chmod 750 /.snapshots
```

### 9.4 Ajustar config y activar
```bash
# editar /etc/snapper/configs/root (límites, ALLOW_USERS, TIMELINE_*)
# editar /etc/conf.d/snapper -> SNAPPER_CONFIGS="root"
sudo systemctl enable --now snapper-timeline.timer snapper-cleanup.timer
sudo systemctl enable --now grub-btrfsd.service
```

### 9.5 Hooks de pacman
`snap-pac` los pone automáticamente en `/usr/share/libalpm/hooks/` (no hay que hacer nada). Verifica:
```bash
pacman -Ql snap-pac | grep hook
```

### 9.6 GRUB
Asegura que detecta otros/snapshots según tu gusto (`/etc/default/grub`) y regenera:
```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
```
El script de grub-btrfs es `/etc/grub.d/41_snapshots-btrfs`.

---

## 10) Chuleta rápida (para el día que tengas prisa)

```bash
# ver snapshots
sudo snapper -c root list

# qué cambió en la última actualización (ej. 7742 pre, 7743 post)
sudo snapper -c root status 7742..7743

# deshacer esa actualización (sistema debe arrancar)
sudo snapper -c root undochange 7742..7743

# restaurar un archivo suelto desde un snapshot
sudo cp /.snapshots/7742/snapshot/etc/mi_archivo /etc/mi_archivo

# snapshot manual antes de tocar algo delicado
sudo snapper -c root create -d "antes-de-X"

# refrescar menú GRUB con snapshots
sudo grub-mkconfig -o /boot/grub/grub.cfg

# estado del demonio que actualiza GRUB automático
systemctl status grub-btrfsd.service

# espacio btrfs
sudo btrfs filesystem usage /
```

**Si no arranca**: GRUB → submenú snapshots → arrancar un `pre` bueno → desde live USB montar `subvolid=5` y hacer:
```bash
mount -o subvolid=5 /dev/nvme0n1p3 /mnt
mv /mnt/@ /mnt/@.broken
btrfs subvolume snapshot /mnt/@snapshots/<NUM_BUENO>/snapshot /mnt/@
umount /mnt && reboot
```

---

## 11) Notas y gotchas específicas de TU equipo

- `/.snapshots` tiene permiso `750` y owner root: por eso muchos comandos van con `sudo`.
- `snapper` deja que `theasker` opere (`ALLOW_USERS="theasker"`), pero la lectura directa de `/.snapshots` puede requerir sudo.
- `grub-btrfsd` vigila `/.snapshots` (no es recursivo) y lanza `grub-mkconfig` cuando detecta cambios. Necesita `inotify-tools` (ya instalado).
- `/boot` NO es un subvolumen btrfs separado raro: tus kernels/initramfs están en `/boot` (dentro de `@`, así que los snapshots SÍ los incluyen). La EFI está en `/boot/efi` (vfat, aparte) — la EFI no se snapshot-ea con btrfs.
- `snap-pac` no está en `/etc/pacman.d/hooks/` (ese dir ni existe); los hooks reales están en `/usr/share/libalpm/hooks/` (paquete). Es lo normal.
- Tienes `btrfs-assistant` instalado: si prefieres GUI para explorar/restaurar, úsalo, pero entiende primero qué hace (esta guía).
- No hay config snapper para `/home`. Es una decisión consciente pendiente.
- Un rollback de `@` **no** revierte tu `/home` ni tu caché de pacman. Eso es una ventaja (datos a salvo) y también un aviso (un config roto en `~/.config` no se arregla con snapshot de root).

---

## 12) Glosario mínimo

- **subvolumen**: división lógica dentro de Btrfs (como una partición flexible). Se monta con `subvol=`.
- **snapshot**: subvolumen que es una foto de otro en un momento dado.
- **COW (copy-on-write)**: solo se copian los bloques que cambian.
- **pre/post**: par de snapshots alrededor de una acción (antes/después).
- **timeline**: snapshots automáticos por tiempo.
- **rollback**: volver el sistema al estado de un snapshot.
- `@`: convención de nombre para el subvolumen raíz del sistema.

---

*Guía generada a partir de la configuración real de este equipo el 2026-12-20. Si cambias el layout, discos o config de snapper, actualiza este documento.*