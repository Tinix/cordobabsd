---
layout: post
title: "Instalar FreeBSD 15.2 con escritorio XFCE"
date: 2026-12-29
lang: es
---

FreeBSD no trae escritorio gráfico: después de instalarlo, arrancás en una consola. Es a propósito, porque vos elegís qué querés sumar. En esta guía armamos un escritorio XFCE completo, liviano y estable, en pocos pasos.

## 1. Preparar el pendrive

Bajá la imagen memstick desde [freebsd.org/where](https://www.freebsd.org/where/) (FreeBSD-15.2-RELEASE-amd64-memstick.img) y grabala en un pendrive. Ojo: el pendrive se borra entero.

Desde Linux:

```
sudo dd if=FreeBSD-15.2-RELEASE-amd64-memstick.img of=/dev/sdX bs=1M status=progress
```

Desde FreeBSD:

```
sudo dd if=FreeBSD-15.2-RELEASE-amd64-memstick.img of=/dev/da0 bs=1m
```

Cambiá `/dev/sdX` o `/dev/da0` por tu pendrive.

## 2. Instalar el sistema base

Arrancá desde el pendrive y seguí el instalador. Para un escritorio:

- **Sistema de archivos:** ZFS, con la opción automática.
- **Usuario:** creá tu usuario y sumalo al grupo `wheel` para poder usar sudo.
- **Servicios:** activá `sshd` y `ntpd` si los vas a usar.

Al terminar, reiniciá y entrá con tu usuario.

## 3. Actualizar e instalar sudo

```
su -
```

```
pkg update && pkg install sudo
```

Habilitá el grupo wheel con `visudo`, descomentando la línea `%wheel ALL=(ALL:ALL) ALL`.

## 4. Driver de video

Instalá los drivers gráficos:

```
sudo pkg install drm-kmod
```

Y cargá el que corresponde a tu placa:

- **AMD moderna:** `sudo sysrc kld_list+=amdgpu`
- **AMD vieja (Radeon HD, R7):** `sudo sysrc kld_list+=radeonkms`
- **Intel:** `sudo sysrc kld_list+=i915kms`

Sumá tu usuario al grupo `video`:

```
sudo pw groupmod video -m tu_usuario
```

## 5. Xorg, XFCE y LightDM

```
sudo pkg install xorg xfce lightdm lightdm-gtk-greeter
```

Habilitá los servicios para que arranquen solos:

```
sudo sysrc dbus_enable=YES lightdm_enable=YES
```

Reiniciá:

```
sudo reboot
```

Te va a recibir la pantalla de login de LightDM. Elegí XFCE y entrás al escritorio.

## 6. Extras recomendados

```
sudo pkg install xfce4-whiskermenu-plugin papirus-icon-theme firefox
```

- **Whisker Menu:** un menú de aplicaciones con buscador. Lo sumás al panel desde "Agregar elementos nuevos".
- **Papirus:** íconos prolijos, y trae el logo de FreeBSD para el botón del menú.

## Listo

Con esto tenés un FreeBSD de escritorio para el día a día. En próximos posts vamos a ver doble monitor, sonido, ZFS y snapshots.

¿Te trabaste en algún paso? Escribinos en la comunidad.
