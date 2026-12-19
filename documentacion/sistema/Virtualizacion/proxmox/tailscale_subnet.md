# Concepto: Tailscale Subnet Router en Proxmox (`103 dev-lxc`)

## ¿Qué es un Subnet Router?
Es un único nodo con Tailscale instalado que actúa como **puente (enrutador)** entre la red privada cifrada de Tailscale (`100.x.y.z`) y toda tu red local doméstica (`192.168.1.0/24`).

Gracias a esto, cualquier dispositivo con Tailscale (tu móvil en 4G/5G o tu VPS) puede acceder a **todos los equipos y servicios de tu casa** (`pve` `.250`, `docker-vm` `.202`, `adguard` `.204`, `crafty` `.205`, clones de `199`) **sin instalar Tailscale en cada uno de ellos**.

---

## ¿Cómo viaja un paquete desde el móvil hasta `docker-vm` (`.202`)?

```text
[Móvil en 4G] ──(Túnel WireGuard cifrado)──> [103 dev-lxc (.203)] ──(LAN vmbr0)──> [102 docker-vm (.202)]
 (Tailscale)                                    (Subnet Router)                       (Sin Tailscale)
```

1. **Ruta en el cliente:** Al activar el Subnet Router, Tailscale añade en tu móvil la ruta `192.168.1.0/24 → túnel hacia 103 (dev-lxc)`.
2. **Cifrado de extremo a extremo hasta casa:** Cuando pides `192.168.1.202:4533` en el móvil, el paquete viaja cifrado con WireGuard por Internet hasta `103`.
3. **Reenvío + SNAT en `103`:** El kernel de `103` tiene `ip_forward=1`. Descifra el paquete y lo envía por `vmbr0` hacia `.202` cambiando la IP origen a `192.168.1.203`.
4. **Respuesta transparente:** `.202` responde a `.203` normalmente (cree que es tráfico local normal), y `103` devuelve la respuesta cifrada al móvil.

---

## Requisitos técnicos en Proxmox para un LXC No Privilegiado (`103`)

1. **Dispositivo `/dev/net/tun`:** Sin él, Tailscale no puede crear la interfaz virtual `tailscale0` dentro del contenedor.
   ```bash
   pct set 103 -dev0 /dev/net/tun,mode=0666
   ```
2. **Reenvío IP en el kernel (`ip_forward`):** Para que `103` pueda pasar paquetes de `tailscale0` (`100.x.y.z`) hacia `eth0` (`192.168.1.203`), dentro de `103` hay que habilitar:
   ```ini
   net.ipv4.ip_forward = 1
   net.ipv6.conf.all.forwarding = 1
   ```
3. **Arranque del Subnet Router dentro de `103`:**
   ```bash
   tailscale up --advertise-routes=192.168.1.0/24
   ```
   *(Y aprobar esa ruta en el panel web de Tailscale Admin Console)*.

---

## Ventajas y única limitación práctica

* **Ventajas:**
  * Un solo punto que mantener y actualizar (`103`).
  * Funciona incluso para dispositivos/contenedores donde no se puede instalar Tailscale (contenedores OCI mínimos, impresoras, router DIGI, placa IPMI/BIOS o el propio hipervisor Proxmox sin ensuciarlo).
  * Si configuras `192.168.1.204` (AdGuard) como DNS en el panel de Tailscale, tu móvil también bloquea anuncios en 4G/5G.
* **Única limitación a conocer:**
  * Si conectas el móvil al WiFi de otra casa/hotel cuyo router también use exactamente el rango `192.168.1.0/24`, el WiFi local podría chocar con `192.168.1.x` de tu casa. En datos móviles 4G/5G o en redes con otro rango (`192.168.0.x`, `10.x.x.x`) funciona siempre al 100%.