# Nube de archivos (OpenCloud)

**Estado:** ✅ En uso

## Qué es

Una nube propia tipo OneDrive, alojada en el server de casa, para mover y usar archivos entre el ordenador, el móvil y el iPad. Hay una carpeta en el ordenador que se sincroniza sola, una app en el iPhone y el iPad que aparece dentro de la app **Archivos** (y por tanto en apps como Documents), y una web.

Elegí [OpenCloud](https://opencloud.eu) porque encaja con la filosofía de Immich:

- **Un solo contenedor**, sin base de datos aparte.
- **Guarda los archivos como carpetas y archivos normales** en el disco, así que se pueden copiar a la copia de seguridad tal cual.
- **Apps oficiales** para Linux, Windows, macOS, iPhone/iPad y Android.

Descartados: Nextcloud (hace lo mismo, pero es mucho más pesado y trae calendario, ofimática y varios contenedores) y Syncthing (sin buena app para iPhone).

Sustituye al antiguo explorador de archivos (File Browser), que se ha retirado: la nube ya permite ver y descargar archivos desde el navegador.

**Archivos:** [`compose.yaml`](compose.yaml)

## Qué necesitas

- El server con Docker y LVM (Ubuntu Server lo configura así por defecto).
- Espacio libre en el disco interno. Aquí empecé con 100 GB y se puede ampliar después sin parar nada.
- La VPN de casa (Tailscale) en el server y en cada dispositivo.

## Cómo se instala

### 1. Espacio propio para la nube

El disco del server usa LVM, que funciona como un "saco" de espacio del que se van sacando trozos. Se crea un volumen solo para la nube, así que si se llena no se come el espacio del sistema ni el de Immich:

```
sudo lvcreate -L 100G -n nube ubuntu-vg
sudo mkfs.ext4 -L nube /dev/ubuntu-vg/nube
sudo mkdir -p /srv/nube
echo "/dev/ubuntu-vg/nube /srv/nube ext4 defaults,noatime 0 2" | sudo tee -a /etc/fstab
sudo systemctl daemon-reload
sudo mount /srv/nube
sudo chown <usuario>:<usuario> /srv/nube
```

- Antes, comprueba el espacio libre del grupo con `sudo vgs` (columna `VFree`).
- La línea de `/etc/fstab` hace que se monte sola en cada arranque.
- Tiene que ser ext4 (o otro sistema de Linux), porque OpenCloud guarda datos en los atributos extendidos de los archivos. Un disco NTFS no sirve.

Para ampliarlo más adelante, sin perder nada y sin parar la nube:

```
sudo lvextend -r -L +50G /dev/ubuntu-vg/nube
```

### 2. Carpeta del proyecto y contraseña del admin

```
mkdir -p /srv/docker/opencloud/config
chmod 700 /srv/docker/opencloud/config
```

Copia [`compose.yaml`](compose.yaml) a `/srv/docker/opencloud/` y cambia `<PUERTO_LOCAL>` por un puerto libre. Después crea el `.env` con la dirección de la nube:

```
cd /srv/docker/opencloud
echo "OC_URL=https://<nombre-del-server>:<PUERTO_VPN>" > .env
chmod 600 .env
```

Para añadir la contraseña del usuario `admin` sin que quede en el historial ni en pantalla:

```
read -rs -p "Contraseña admin nube: " P && echo && printf "INITIAL_ADMIN_PASSWORD='%s'\n" "$P" >> .env
```

Tiene que tener al menos 8 caracteres, con mayúscula, minúscula, número y un símbolo (que no sea la comilla simple).

### 3. Arrancar

```
docker compose up -d
docker logs -f opencloud
```

La primera vez genera su configuración y sus claves internas en `./config`. Para comprobar que responde:

```
curl -s http://127.0.0.1:<PUERTO_LOCAL>/status.php
```

### 4. Publicarlo solo dentro de la VPN

`tailscale serve` hace de puerta: coge el puerto interno y lo ofrece con HTTPS y un certificado válido solo a los equipos de la tailnet. Las apps del iPhone y del iPad exigen HTTPS, por eso no vale con la IP sin más.

```
sudo tailscale serve --bg --https=<PUERTO_VPN> http://127.0.0.1:<PUERTO_LOCAL>
tailscale serve status
```

Tiene que salir como **tailnet only**. Si pone **Funnel**, está abierto a internet.

### 5. Primer acceso y usuario personal

1. Con la VPN activa, entra en `https://<nombre-del-server>:<PUERTO_VPN>` como `admin`.
2. En tu icono → **Administración → Usuarios**, crea tu usuario personal con una contraseña larga y distinta.
3. Usa ese usuario en todos los dispositivos y deja `admin` solo para gestionar.

### 6. Dispositivos

- **iPhone / iPad:** instala la app **OpenCloud** de la App Store, pon la dirección de la nube y entra. Para tenerla en cualquier app, abre **Archivos** → **Explorar** → ··· → **Editar** y activa OpenCloud. En los ajustes de la app, activa el bloqueo con código y Face ID.
- **Documents (Readdle) en el iPad:** la nube aparece en **Mis archivos**, en las ubicaciones de "Archivos". Se abre el archivo, se edita y, al guardar, se sube solo.
- **Ubuntu:** la app oficial es un AppImage que se descarga de la [página de versiones](https://github.com/opencloud-eu/desktop/releases). Conviene comprobar el `.sha256` antes de abrirlo, darle permiso de ejecución y elegir una carpeta para sincronizar, por ejemplo `~/Nube`. Si se queja de FUSE: `sudo apt install libfuse2t64`.

## Seguridad

- **Solo por VPN:** el contenedor escucha únicamente en el propio server, y `tailscale serve` lo publica solo para la tailnet. Desde la red de casa y desde internet no se ve.
- **Reglas de la VPN:** las reglas de acceso de la tailnet limitan qué miembros pueden llegar a la nube.
- **Solo el inicio de sesión de OpenCloud:** el acceso con usuario y contraseña "a pelo" por WebDAV está desactivado.
- **Enlaces para compartir** siempre con contraseña, y sin enlaces de invitado.
- **Contenedor con permisos mínimos:** usuario normal (no root), `no-new-privileges` y sin ninguna capacidad especial del sistema (`cap_drop: ALL`).
- **Usuario personal** para el día a día, y `admin` solo para administrar.
- **Sin verificación en dos pasos:** el inicio de sesión integrado de OpenCloud no la ofrece. Haría falta un proveedor de identidad externo (Keycloak, Authelia...). La segunda capa es la VPN: para llegar hay que estar en la tailnet con un dispositivo aprobado.

## Problemas y soluciones

- **Problema:** después de iniciar sesión salía "Not logged in" y volvía a pedir entrar. En el log aparecía `failed to verify access token ... connection refused`.
  **Causa:** al validar la sesión, OpenCloud se conecta a su propia dirección de la VPN. Pero el contenedor estaba en la red interna de Docker, y `tailscale serve` solo atiende conexiones que llegan por la VPN o desde el propio server.
  **Solución:** `network_mode: host` y `PROXY_HTTP_ADDR` en `127.0.0.1`. Antes de hacerlo, comprobé que todos los servicios internos de OpenCloud escuchan en `127.0.0.1`, para no abrir nada nuevo a la red de casa:

  ```
  ss -ltn | grep -E ':9[0-9]{3}'
  ```

- **Problema:** `tailscale serve` da `Access denied: serve config denied`.
  **Solución:** necesita `sudo`, salvo que se haya configurado `tailscale set --operator=<usuario>`.

- **Problema:** caracteres como `$` o `#` en la contraseña del `.env` se interpretan mal.
  **Solución:** guardarla entre comillas simples, como en el paso 2.

## Si se rompe

- **No carga la web:** `docker ps` (¿está `opencloud` en marcha?), `docker logs --tail 50 opencloud` y `tailscale serve status`.
- **¿Está montado el volumen?** `findmnt /srv/nube`. Si no lo está, el contenedor arrancaría sobre una carpeta vacía: no subas nada y monta primero (`sudo mount /srv/nube`).
- **Volver a una configuración anterior:** antes de cada cambio guardo una copia `compose.yaml.bak-AAAA-MM-DD` en la carpeta del proyecto.
- **Actualizar:** cambia la versión de la imagen en `compose.yaml` (lee antes las notas de versión) y ejecuta `docker compose pull && docker compose up -d`.
- **Copia de seguridad:** los archivos de `/srv/nube` y la carpeta `/srv/docker/opencloud` (que incluye `config` y `.env`, con claves) se añadirán a la copia diaria automática al disco externo, que está en preparación. Ver [Copia de seguridad](../copia-seguridad/).

<!--
Revisado: sin IPs, dominios, puertos reales, nombres de red, usuarios ni contraseñas.
-->
