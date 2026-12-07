# Cámara Imou en local y sin nube

**Estado:** ✅ En uso

## Qué es

Una cámara Imou con cable funcionando dentro de Home Assistant (HA), 100 % en local y sin la nube de Imou. Tendrás:

- vídeo en directo y giro con flechas desde el móvil;
- aviso al móvil con foto al detectar movimiento;
- clips de 30 s guardados en tu servidor, que se borran solos a los 7 días;
- la cámara aislada de Internet.

Probado con una **Imou Ranger 2C (IPC-TA22C-G)**. Otras Imou con cable funcionan igual o casi igual, porque Imou es la marca doméstica de Dahua.

**Archivo:** [`camara_entrada.yaml`](camara_entrada.yaml) (paquete de Home Assistant con todo lo de esta guía)

## Qué necesitas

- Home Assistant funcionando (aquí, en Docker con `network_mode: host`). Las versiones actuales ya traen **go2rtc** y **ffmpeg**, no hay que instalar nada más.
- La app de Home Assistant en el móvil, para los avisos.
- La app Imou Life, solo para el alta inicial y los ajustes.
- Acceso al router para reservar la IP y cortar Internet a la cámara.
- Opcional: una VPN para ver HA fuera de casa sin abrir puertos.

**Lo que no merece la pena:** abrir la cámara y meterle una ESP32 con ESPHome. El sensor de imagen va por un bus de vídeo al chip de la cámara y una ESP32 no puede manejarlo. Usar el RTSP/ONVIF que la cámara ya trae es mucho mejor.

> En todos los pasos: **haz una copia de cualquier fichero antes de tocarlo**.

## Paso 1. Comprueba el modelo

Esta guía sirve para cámaras Imou **con cable de corriente**, porque tienen RTSP y ONVIF siempre activos. Las de batería (Cell, Cell Go...) se duermen para ahorrar y no dan vídeo continuo en local.

1. Mira la etiqueta o abre Imou Life → la cámara → engranaje → **Información del dispositivo**.
2. Apunta el modelo (por ejemplo IPC-TA22C-G).
3. En esa pantalla verás el **código de seguridad**. Lee el Paso 3: no siempre sirve como contraseña.

Si el modelo empieza por `IPC-` y va enchufado, adelante.

## Paso 2. Pon la cámara en tu red con IP fija

HA y la cámara tienen que verse dentro de la misma red local.

1. Da de alta la cámara en Imou Life de forma normal, en tu WiFi (puede ser una red IoT si el servidor de HA llega a ella).
2. En el router, **reserva su IP** (reserva DHCP). En esta guía la llamo `<IP_CAMARA>`.
3. **No actives el aislamiento de dispositivos** para la cámara: corta la conexión en los dos sentidos y HA tampoco podrá verla.
4. Comprueba desde el servidor que responde:

```bash
ping <IP_CAMARA>
nc -zv <IP_CAMARA> 554   # RTSP
nc -zv <IP_CAMARA> 80    # ONVIF
```

Si los dos puertos dicen *succeeded* u *open*, la red está bien.

## Paso 3. Ponle una contraseña conocida

Necesitas la contraseña local del usuario `admin`. Lo más fiable es ponerla tú desde Imou Life: el código de la etiqueta **a veces no funciona**, porque la app puede haber puesto una contraseña oculta al dar de alta la cámara.

1. Imou Life → la cámara → engranaje → **Contraseña del dispositivo** (o "Cambiar contraseña").
2. Pon una contraseña larga y guárdala en tu gestor de contraseñas.
3. Si al dar de alta la app pregunta si quieres cambiar la contraseña, **di que sí**.

- **Cuidado con los intentos fallidos:** la cámara se bloquea un rato. Espera unos 30 minutos o desenchúfala y vuelve a enchufarla.
- **Si no hay manera:** resetéala (botón de reset unos 10 s), dala de alta otra vez y pon tú la contraseña.

En la guía uso `<PASSWORD>`.

## Paso 4. Prueba el vídeo antes de tocar HA

Probar el RTSP primero te dice si la IP y la contraseña son correctas. Las Imou usan las mismas direcciones que Dahua:

```
# Calidad alta (1080p, H.265)
rtsp://admin:<PASSWORD>@<IP_CAMARA>:554/cam/realmonitor?channel=1&subtype=0

# Calidad baja (640x480, H.264), ideal para el móvil
rtsp://admin:<PASSWORD>@<IP_CAMARA>:554/cam/realmonitor?channel=1&subtype=1
```

- **Opción fácil:** en VLC, Medio → Abrir ubicación de red y pega la dirección.
- **Desde el servidor:**

```bash
ffprobe -rtsp_transport tcp "rtsp://admin:<PASSWORD>@<IP_CAMARA>:554/cam/realmonitor?channel=1&subtype=1"
```

Si da *401 Unauthorized*, la contraseña está mal: vuelve al Paso 3 sin insistir para no bloquearla.

## Paso 5. Añade la cámara a HA con ONVIF

Usa la integración **ONVIF**, no la de Imou. La de Imou va por la nube y deja de funcionar en cuanto le cortes Internet.

1. Ajustes → Dispositivos y servicios. Si aparece la tarjeta **Imou** descubierta: tres puntos → **Ignorar**.
2. **Añadir integración** → **ONVIF**.
3. Si la encuentra sola, elígela. Si no, a mano: host `<IP_CAMARA>`, puerto `80`, usuario `admin`, contraseña `<PASSWORD>`.
4. Ponle un nombre corto, por ejemplo "Cámara entrada". De él salen los nombres de las entidades.

| Entidad | Para qué | Qué hacer |
|---|---|---|
| Cámara principal (1080p H.265) | Grabar con buena calidad | Dejarla |
| Cámara secundaria (640x480 H.264) | Directo en el móvil, carga rápida | **Activarla**: viene desactivada (entidad → engranaje → Activar) |
| Sensor de movimiento (`..._motion_alarm`) | Disparar avisos y grabaciones | Dejarlo |
| Botón "Set system date and time" | Poner la cámara en hora | Dejarlo (Paso 8) |
| Enfoque, infrarrojos, limpiaparabrisas | No hacen nada en este modelo | Ocultarlos |

En esta guía las entidades se llaman `camera.CAMARA_PRINCIPAL`, `camera.CAMARA_SUB`, `binary_sensor.CAMARA_motion_alarm` y `button.CAMARA_set_system_date_and_time`. Cámbialas por las tuyas.

**Activa la precarga** en la cámara principal: entidad → engranaje → **Precargar transmisión** (Preload stream). Así los clips incluyen los segundos de antes del movimiento.

## Paso 6. Tarjeta en el panel y flechas para girarla

La Ranger 2C gira por ONVIF, pero con el valor por defecto (0.1) **no se mueve**: hace falta `distance: 0.5`.

### 6.1 Carpeta de paquetes

En `configuration.yaml` añade, si no lo tienes:

```yaml
homeassistant:
  packages: !include_dir_named packages
  allowlist_external_dirs:
    - /media/camara_entrada
```

Crea la carpeta `packages` y copia dentro [`camara_entrada.yaml`](camara_entrada.yaml). Contiene los scripts de giro (este paso), las automatizaciones (Paso 7) y la hora (Paso 8).

Si cada toque gira demasiado poco o demasiado, ajusta `continuous_duration` (0.2 a 0.6).

### 6.2 La tarjeta

En el panel: Editar → Añadir tarjeta → **Manual**, y pega:

```yaml
type: vertical-stack
cards:
  - type: picture-entity
    entity: camera.CAMARA_SUB
    camera_view: live
    show_name: false
  - type: tile
    entity: binary_sensor.CAMARA_motion_alarm
    name: Movimiento
  - type: horizontal-stack
    cards:
      - {type: button, icon: mdi:arrow-left, show_name: false, tap_action: {action: perform-action, perform_action: script.camara_izquierda}}
      - {type: button, icon: mdi:arrow-up, show_name: false, tap_action: {action: perform-action, perform_action: script.camara_arriba}}
      - {type: button, icon: mdi:arrow-down, show_name: false, tap_action: {action: perform-action, perform_action: script.camara_abajo}}
      - {type: button, icon: mdi:arrow-right, show_name: false, tap_action: {action: perform-action, perform_action: script.camara_derecha}}
  - type: button
    name: Grabaciones
    icon: mdi:filmstrip-box-multiple
    tap_action: {action: navigate, navigation_path: /media-browser/browser}
```

Se usa la cámara secundaria en directo porque carga al instante en el móvil.

## Paso 7. Aviso con foto, clip y borrado a los 7 días

Al detectar movimiento, HA saca una foto, te avisa al móvil con ella, graba 30 s (más los 5 s anteriores) y lo guarda en el servidor. Cada noche borra los clips de más de 7 días.

### 7.1 Carpeta en el servidor (solo si HA va en Docker)

Monta una carpeta en `/media` en tu `docker-compose.yml`:

```yaml
services:
  homeassistant:
    volumes:
      - ./config:/config
      - ./media:/media
```

```bash
mkdir -p ./media/camara_entrada
docker compose up -d
```

Con Home Assistant OS no hace falta: `/media` ya existe.

### 7.2 La app del móvil

Instala la app **Home Assistant**, inicia sesión y acepta las notificaciones. Busca en Herramientas para desarrolladores → Acciones el servicio `notify.mobile_app_...` de tu móvil y ponlo en `camara_entrada.yaml` en lugar de `notify.mobile_app_TU_MOVIL`.

### 7.3 Qué hace cada parte

- **Foto primero:** el aviso llega en un segundo con la imagen del momento.
- **Mismo `tag`:** el segundo aviso ("Clip guardado") sustituye al primero y llega en silencio (`passive`).
- **`lookback: 5`:** incluye los 5 s anteriores. Solo funciona con la precarga activada.
- **`delay` final y `mode: single`:** unos 90 s de pausa entre avisos para que no lleguen 20 seguidos.

### 7.4 Aplica y prueba

1. Herramientas para desarrolladores → YAML → **Comprobar configuración**. Sin errores.
2. Reinicia HA (hace falta por `allowlist_external_dirs` y `shell_command`).
3. Pasa por delante de la cámara: llega el aviso con foto y, a los 35 s, el de "Clip guardado".
4. Los clips están en **Multimedia → Local Media → camara_entrada**.

Ojo con las comillas en las plantillas `{{ ... }}`: si falta una, la automatización se desactiva sin avisar mucho.

## Paso 8. Corta Internet a la cámara y mantenla en hora

### 8.1 Cortar Internet en el router

Usa el **control parental** del router: crea un perfil "Cámara", añade la cámara y **pausa Internet** de forma permanente. En otros routers busca "bloquear acceso a Internet" o una regla que deniegue la salida a Internet de `<IP_CAMARA>`.

- **No uses "Bloquear" el dispositivo:** lo expulsa de la WiFi y HA tampoco la verá.
- **No uses el aislamiento de dispositivos:** corta también la red local.

**Comprueba:** la app Imou Life ya no muestra vídeo, pero HA sí.

### 8.2 Hora de la cámara

Sin Internet, el reloj de la cámara se desfasa. La automatización `camara_hora` de `camara_entrada.yaml` la pone en hora cada noche y al arrancar HA.

### 8.3 Firewall en el servidor (opcional)

Si el servidor usa UFW, puedes impedir que la cámara llegue a nada del servidor salvo a HA. La cámara sí necesita llegar al puerto de HA (8123 por defecto), porque ahí envía los eventos de movimiento por ONVIF.

```bash
sudo ufw insert 1 allow proto tcp from <IP_CAMARA> to any port 8123 comment "camara: eventos ONVIF a HA"
sudo ufw insert 2 deny from <IP_CAMARA> comment "camara: sin acceso al server"
sudo ufw status numbered
```

Las dos reglas tienen que quedar **por encima** de cualquier regla que permita toda tu red local. Después, comprueba que el aviso de movimiento sigue llegando.

## Problemas y soluciones

| Síntoma | Causa probable | Solución |
|---|---|---|
| RTSP u ONVIF dan 401 | La contraseña no es el código de la etiqueta | Pon una contraseña desde Imou Life (Paso 3). Espera 30 min si se ha bloqueado |
| HA no encuentra la cámara | Aislamiento de dispositivos o redes distintas | Quita el aislamiento; comprueba con `nc -zv <IP_CAMARA> 554` |
| Deja de verse al cortar Internet | Integración Imou (nube) o "Bloquear" en el router | Usa ONVIF y la pausa del control parental |
| Las flechas no la mueven | `distance` demasiado baja | Usa `distance: 0.5` |
| El clip no incluye lo de antes | Precarga desactivada | Activa "Precargar transmisión" |
| El aviso llega sin foto | Ruta mal o carpeta no permitida | Revisa `allowlist_external_dirs` y que la ruta empiece por `/media/local/` |
| No llegan avisos de movimiento | Firewall o automatización desactivada | Revisa el orden de las reglas UFW y que la automatización esté activa |
| La hora del vídeo va desfasada | Cámara sin Internet | Automatización del Paso 8.2 |

## Si se rompe

Repasa la lista:

- [ ] IP de la cámara reservada en el router
- [ ] Contraseña propia puesta y guardada
- [ ] Integración Imou ignorada; ONVIF añadida
- [ ] Cámara secundaria activada y precarga activa en la principal
- [ ] Aviso con foto llega al móvil y el clip aparece en Multimedia
- [ ] Limpieza de 7 días y sincronización de hora activas
- [ ] Internet cortado a la cámara (Imou Life ya no la ve, HA sí)
