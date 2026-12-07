# Servidor: Home Assistant, Immich y Alexa

**Estado:** ✅ En uso

## Qué es

La base de todo lo demás: un servidor en casa, siempre encendido, con Ubuntu y Docker. Dentro corren:

- **Home Assistant** (HA): el centro de la domótica.
- **Puente Matter** ([Home Assistant Matter Hub](https://github.com/RiDDiX/home-assistant-matter-hub)): presenta dispositivos de HA a **Alexa** como si fueran dispositivos Matter, en local.
- **Immich**: las fotos, en casa y sin nube.

Desde fuera de casa se entra por una **VPN**, sin abrir puertos en el router.

## Qué necesitas

- Un ordenador que pueda estar siempre encendido (un mini PC vale) con Ubuntu Server.
- Docker y Docker Compose.
- Un Echo compatible con Matter para Alexa.
- Un disco externo para las [copias de seguridad](../copia-seguridad/).

## Cómo se instala

### 1. Docker

Sigue la guía oficial: https://docs.docker.com/engine/install/ubuntu/

Organiza cada servicio en su carpeta, con su `compose.yaml` y su `.env` (los `.env` con contraseñas **nunca** se suben a Git):

```
/srv/docker/
├── homeassistant/   compose.yaml, .env, config/, media/
└── immich/          docker-compose.yml, .env, library/
```

### 2. Home Assistant

`compose.yaml` mínimo:

```yaml
services:
  homeassistant:
    image: ghcr.io/home-assistant/home-assistant:stable
    container_name: homeassistant
    restart: unless-stopped
    network_mode: host          # imprescindible para descubrir dispositivos (Gree, Matter, ONVIF...)
    environment:
      - TZ=Europe/Madrid
    volumes:
      - ./config:/config
      - ./media:/media          # grabaciones del timbre y la cámara
      - /etc/localtime:/etc/localtime:ro
```

```bash
docker compose up -d
```

Abre `http://<IP_SERVER>:8123` y crea el usuario administrador.

**Por qué `network_mode: host`:** muchas integraciones descubren los aparatos con mensajes a toda la red (broadcast o mDNS). Con la red de Docker por defecto esos mensajes no salen del contenedor y los dispositivos no aparecen.

**HACS:** para integraciones de la comunidad (como Huawei Solar), instala HACS siguiendo https://hacs.xyz/docs/use/

### 3. Puente Matter para Alexa

1. En HA, crea un **token de larga duración**: tu perfil → Seguridad → Tokens de acceso de larga duración. Guárdalo en el `.env`, nunca en el `compose`.
2. Añade el puente al mismo `compose.yaml` que HA, también con `network_mode: host` (Matter lo necesita). Sigue la guía de instalación del proyecto: https://riddix.github.io/home-assistant-matter-hub/
3. Pon un **usuario y contraseña** a su interfaz web (variables `HAMH_HTTP_AUTH_USERNAME` y `HAMH_HTTP_AUTH_PASSWORD`).
4. Desde su interfaz web, crea un bridge con un **filtro** que incluya solo las entidades que quieres en Alexa.
5. En la app de Alexa: Dispositivos → + → Añadir dispositivo → **Matter** y escanea el código QR que muestra el bridge.

Para añadir un dispositivo más adelante, inclúyelo en el filtro. **No vuelvas a emparejar**: Alexa lo descubre solo o con "Detectar dispositivos".

### 4. Immich

Sigue la guía oficial con Docker Compose: https://immich.app/docs/install/docker-compose

### 5. Acceso remoto

Usa una VPN (por ejemplo Tailscale o WireGuard) en el servidor y en los móviles. En la app de HA del móvil, pon como URL externa la dirección del servidor dentro de la VPN. Así no hay que abrir ningún puerto a Internet.

## Buenas prácticas de seguridad

- Un usuario de HA por persona y verificación en dos pasos en las cuentas de administrador.
- Bloqueo de IP tras intentos fallidos en `configuration.yaml`:

  ```yaml
  http:
    ip_ban_enabled: true
    login_attempts_threshold: 5
  ```

  Si te bloqueas, borra tu IP de `ip_bans.yaml` y reinicia HA.
- No abras puertos en el router.
- Haz copia antes de tocar cualquier fichero de configuración.

## Problemas y soluciones

- **Un dispositivo no aparece en HA aunque responde al ping:** casi siempre es la red de Docker. Comprueba que HA usa `network_mode: host`.
- **Las tarjetas personalizadas salen en rojo en el iPhone:** la app guarda en caché la versión anterior. En la app de HA: Ajustes → Companion App → Depuración → **Restablecer caché del frontend**, y cierra y abre la app.
- **Si pulsas "cerrar todas las sesiones" en tu perfil,** también se invalidan los tokens de larga duración y el puente Matter deja de funcionar hasta que pongas uno nuevo.

## Si se rompe

- Mira qué contenedores están corriendo: `docker ps`. Para ver los errores de uno: `docker logs --tail 100 <contenedor>`.
- Para reiniciar un servicio: `docker compose restart` en su carpeta.
- Si se rompe el servidor entero, todo lo necesario para volver a montarlo está en la [copia de seguridad](../copia-seguridad/), incluido el emparejamiento del puente Matter con Alexa.
