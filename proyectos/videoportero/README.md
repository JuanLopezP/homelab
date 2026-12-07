# Videoportero local

**Estado:** ✅ En uso

Timbre con cámara que avisa al móvil y a Alexa y graba en el server, todo en local, sin nube.

**Archivos:** [`timbre.yaml`](timbre.yaml) (paquete de Home Assistant) · [`panel-timbre.yaml`](panel-timbre.yaml) (panel)

## Guía para instalarlo en una mañana

Equipo: **Reolink Video Doorbell WiFi (D340W) con carillón**, alimentado a 24 V por los dos hilos del timbre actual, integrado en Home Assistant (HA) sin nube y sin Frigate.

Tiempo estimado: 2–3 horas. La primera hora es la instalación física y el resto es software.

---

## 0. Lista de compra

| Qué | Para qué | Precio aprox. |
|---|---|---|
| Reolink Video Doorbell WiFi **con Chime** (pack) | Timbre con cámara y el carillón que suena dentro de casa. El carillón antiguo de 230 V deja de servir. | 100–130 € |
| Solo si no tienes un enchufe a mano: módulo Mean Well IRM-20-24ST en la caja de registro. **El timbre ya trae un alimentador de enchufe de 24 V con un alargador de 4,5 m.** | Da corriente al timbre por los dos hilos | 0 € (o 10–15 €) |
| Regletas o bornas Wago y cinta aislante | Empalmes | 3–5 € |

**Herramientas:** destornilladores plano y de estrella, buscapolos o multímetro, taladro si cambian los agujeros, y el móvil con la app **Reolink** instalada.

**El timbre ya trae un alimentador de enchufe de 24 V a 0,5 A, con un alargador de 4,5 m.** Si hay un enchufe a menos de unos 6 m de donde salen los dos hilos del pulsador, no necesitas comprar nada más: enchufas el alimentador y empalmas el alargador a los dos hilos con Wago. Si no hay enchufe cerca, usa el módulo en la caja de registro, como se explica a continuación.

**Qué alimentador comprar.** El timbre acepta **12–24 V AC o 24 V DC** y consume poco, unos 5 W. Una fuente de 24 V DC de 10–15 W va sobrada.

- **Opción recomendada: módulo encapsulado de 230 V a 24 V DC en la caja de encima de la puerta** (unos 8–15 €). Es una fuente pequeña, del tamaño de una caja de cerillas, que va dentro de la caja de registro. Busca una de marca certificada, por ejemplo **Mean Well IRM-20-24ST**. El sufijo **ST** indica que trae bornas de tornillo; sin él tiene patillas para soldar. Evita los módulos sin marca. Solo necesita que en esa caja haya **fase y neutro de 230 V**.
- **Si en esa caja no hay neutro, pero hay un enchufe cerca:** usa un **alimentador de enchufe de 24 V DC de 1 A o más** (unos 10–15 €), y su cable llega a los dos hilos. No hay que tocar 230 V.
- **Transformador de carril DIN:** solo te hace falta si la única fase y neutro disponibles están en el cuadro.

**Cómo saber de dónde sale la alimentación** (con un buscapolos o multímetro, unos 10 €):
1. Con la luz encendida, abre con cuidado la caja de encima de la puerta, sin tocar los cables. Haz una foto.
2. Busca un cable **azul**, que es el neutro, y uno **marrón, negro o gris**, que es la fase. Son los que vienen del cuadro o de otra caja.
3. Con el buscapolos, comprueba cuál tiene fase. Con el multímetro en AC, entre fase y neutro deberías medir unos 230 V.
4. Baja los magnetotérmicos del cuadro uno a uno hasta que desaparezca la tensión. Así sabes qué circuito es y cuál bajar al trabajar.

---

## 1. Instalación física (unos 60 min)

> ⚠️ **Antes de tocar nada, baja el diferencial o el magnetotérmico del circuito del timbre** y comprueba con el buscapolos que en los dos hilos del pulsador **no hay tensión**.

1. **Quita el carillón viejo.** Haz una foto de cómo está cableado. Identifica los **dos hilos que van al pulsador** de la calle.
2. **Aísla esos dos hilos de los 230 V.** No pueden seguir conectados a la fase ni al neutro en ningún sitio. A partir de ahora solo llevarán 24 V.
   - **Con módulo en la caja (recomendado):** con el circuito **sin tensión**, conecta la entrada AC del módulo (L y N) a la fase y al neutro de la caja con bornas Wago. Conecta la salida (+V y −V) a los dos hilos que van al pulsador. Deja el módulo **dentro de la caja cerrada**, sujeto con brida o cinta de doble cara, y que no queden cobres al aire. Si no lo ves claro, pide a un electricista que lo haga en 15 minutos.
   - **Con alimentador de enchufe:** empalma su cable de salida a los dos hilos del pulsador con Wago. Deja el alimentador sin enchufar todavía.
3. **En la puerta:** quita el pulsador viejo. Si hace falta, agranda la caja o el agujero. Atornilla el soporte del Reolink. Si la pared es irregular, usa la cuña de 15° que trae.
4. Conecta los dos hilos a los **dos tornillos del Reolink**. Con 24 V DC, revisa en el manual del timbre si sus bornas tienen polaridad. Si después no se enciende, quita la tensión y cambia los dos hilos de borna.
5. **No le pongas microSD.** Todo se graba en el servidor, dentro de casa. Así, si roban el timbre, no hay vídeos en él.
6. Encaja el timbre en el soporte y aprieta el tornillo de seguridad.
7. **Da la corriente** (enchufa el alimentador o sube el diferencial). El LED del timbre se encenderá y oirás una voz.
8. **Enchufa el carillón Reolink** en un enchufe en el centro de la casa.

---

## 2. Alta en el WiFi con la app Reolink (unos 20 min)

0. **Antes, crea una red WiFi solo para el timbre.** En la app del router, activa una red IoT separada (si tu router lo permite) con un nombre (`<RED_IOT>`) y una contraseña distinta de la de tu WiFi principal. Si te deja elegir, usa 5 GHz. **No uses la Red de invitados**, porque está aislada y HA no vería el timbre. Si algún día roban el timbre, solo tendrás que cambiar esta contraseña.
1. En el iPhone, abre la app **Reolink → "+"** y escanea el QR del timbre. Sigue el asistente: elige la red **`<RED_IOT>`** que acabas de crear, y escanea con el timbre el QR que aparece en el móvil.
2. **Ponle de nombre "Timbre"** (exactamente así). Con ese nombre funcionan sin cambios los archivos de configuración.
3. **Crea una contraseña de administrador fuerte** y apúntala. HA la va a necesitar.
4. **Empareja el carillón:** en la app, *Ajustes del timbre → Carillón → Añadir*, y pulsa el botón del timbre cuando lo pida.
5. **Actualiza el firmware** si la app lo ofrece.
6. **Activa los servicios locales:** *Ajustes → Red → Avanzado → Configuración de puertos* y activa **HTTP, RTSP y ONVIF**. Si no los activas, HA no podrá conectarse.
7. **Grabación:** no hace falta configurarla en la app. Sin microSD, el timbre no graba nada en sí mismo: lo graba todo HA en el servidor.
8. **Fija la IP del timbre** con una reserva de dirección (DHCP) en el router. No pongas IP fija en el propio timbre.

---

## 2b. Dejarlo 100 % local, sin salida a Internet (unos 15 min)

Hazlo **cuando HA ya funcione con el timbre** (después del paso 3). Así, si algo falla, sabrás que no es por el bloqueo.

**Nada de la configuración de HA depende de la nube de Reolink.** La integración habla con el timbre directamente por tu red:
- Los eventos llegan por "TCP push" local.
- El vídeo llega por RTSP local.
- Las grabaciones se guardan solo en tu servidor.

Fuera de casa entras a HA por la VPN, y HA está en casa junto al timbre, así que todo sigue funcionando.

**1. En la app Reolink, cuando estés en casa:**
- *Ajustes → Red → Avanzado*: **desactiva UPnP**. Si tu firmware tiene la opción **UID / P2P**, desactívala también. Deja activados HTTP, RTSP y ONVIF.
- Desactiva las **notificaciones push de Reolink** y, si la tiene, la opción de **nube / Reolink Cloud**. Los avisos los da HA.
- **Hora:** *Ajustes → Sistema → Fecha y hora → NTP*. Pon como servidor `<IP_SERVER>` (ver punto 3) y la zona horaria Europa/Madrid.

**2. En el router, para cortar Internet al timbre:**
- Con los **controles parentales** del router, crea un perfil "Timbre" y añade el timbre como dispositivo.
- En el perfil, **pausa Internet** o pon el tiempo permitido a 0. Eso corta la salida a Internet, pero el timbre sigue dentro de tu red local.
- ⚠️ **No uses "Bloquear dispositivo" ni la lista negra.** Esas opciones lo echan del WiFi y HA dejaría de verlo.
- Si tu router no permite pausar solo Internet, se puede hacer con una regla en el servidor.

**3. Servidor de hora local:** sin Internet, el timbre no puede poner la hora, y las grabaciones saldrían con la fecha mal. Levanta un servidor NTP diminuto en Docker en tu servidor. Consume prácticamente nada.
```yaml
# añadir a tu docker-compose.yml
  ntp:
    image: cturra/ntp:latest
    container_name: ntp
    restart: unless-stopped
    ports:
      - "123:123/udp"
    environment:
      - NTP_SERVERS=time.cloudflare.com,es.pool.ntp.org
      - TZ=Europe/Madrid
```
`docker compose up -d ntp`. El servidor sí tiene Internet y da la hora al timbre por la red local.

**4. Comprobación:** pulsa el timbre. Te tienen que llegar el aviso y el vídeo como antes. Al día siguiente, mira que la hora del timbre en la app Reolink sea correcta.

**Lo que se pierde, y no importa:** la app Reolink fuera de casa, porque para eso usas HA por la VPN. También las actualizaciones automáticas de firmware. Una o dos veces al año, quita la pausa 10 minutos en el router, actualiza desde la app y vuelve a pausar.

**Lo único que sale de casa:** el texto del aviso al iPhone ("Están llamando a la puerta") pasa por el servicio de notificaciones de Apple. Eso ocurre con cualquier notificación de iPhone. La foto y el vídeo los descarga el propio iPhone desde tu HA por la VPN, así que no salen de tu red.

## 3. Home Assistant (unos 45 min)

### 3.1 Integración Reolink
*Ajustes → Dispositivos y servicios → Añadir integración → **Reolink***. Introduce la IP reservada (`<IP_TIMBRE>`), el usuario administrador y la contraseña.

Comprueba en el dispositivo que aparecen estas entidades. Los nombres exactos pueden variar según el idioma de HA:
- `binary_sensor.timbre_visitor`: se activa cuando pulsan el timbre.
- `binary_sensor.timbre_person`: se activa cuando el timbre detecta una persona.
- `camera.timbre_fluent`: el vídeo en directo, compatible con el iPhone.

**Si tus entidades tienen otro nombre** (por ejemplo `_visitante` o `_fluido`), haz un buscar y reemplazar en `timbre.yaml` antes de copiarlo.

En la entidad `camera.timbre_fluent`, abre el engranaje y activa **"Precargar flujo" (Preload stream)**. Así los clips incluyen los segundos de antes de que llamaran.

### 3.2 Carpeta de grabaciones (HA en Docker)
Comprueba que en tu `docker-compose.yml` de HA está montada una carpeta para los medios, por ejemplo:
```yaml
    volumes:
      - ./config:/config
      - ./media:/media        # <- añade esta línea si no la tienes
```
Si la añades, haz `docker compose up -d` para recrear el contenedor. Después crea la subcarpeta: `mkdir -p ./media/timbre`.

### 3.3 App de HA en cada iPhone
En cada iPhone de casa:
1. Instala **Home Assistant** desde la App Store e inicia sesión. Mejor que cada persona tenga su propio usuario de HA.
2. Acepta las notificaciones. En *Ajustes del iPhone → Notificaciones → Home Assistant*, activa **"Notificaciones urgentes"**, que es la opción Time Sensitive.
3. En HA, en *Herramientas para desarrolladores → Acciones*, busca `notify.mobile_app_` para ver cómo se llama cada iPhone. Pon esos nombres en `timbre.yaml`, en el grupo `iphones_casa`.

### 3.4 Copiar la configuración
1. Copia `timbre.yaml` en `/config/packages/timbre.yaml`. Crea la carpeta `packages` si no existe.
2. En `configuration.yaml`, añade lo siguiente dentro del bloque `homeassistant:`. Si ya tienes un bloque `homeassistant:`, fusiónalo con el tuyo en vez de duplicarlo.
```yaml
homeassistant:
  packages: !include_dir_named packages
  media_dirs:
    local: /media
  allowlist_external_dirs:
    - /media/timbre
```
3. En *Herramientas para desarrolladores → YAML*, pulsa **Comprobar configuración** y, si sale bien, **Reiniciar**.

### 3.5 Panel del timbre
*Ajustes → Paneles → Añadir panel*. Llámalo **"Timbre"**, con la URL `dashboard-timbre`. Ábrelo, entra en el editor (lápiz → tres puntos → **Editor de configuración en bruto**) y pega el contenido de `panel-timbre.yaml`.

### 3.6 Aviso por Alexa
1. En tu bridge Matter, **expón la entidad `binary_sensor.timbre_llamando`**. Alexa la verá como un sensor de presencia llamado "Timbre llamando".
2. En la **app Alexa → Más → Rutinas → "+"**:
   - **Cuando:** Casa inteligente → Timbre llamando → detecta presencia.
   - **Acción:** Alexa dice → *Personalizado* → "Están llamando a la puerta". Elige en qué Echos suena.
   - Guarda la rutina.

---

## 4. Prueba final (10 min)

- [ ] Pulsa el timbre. Suena el **carillón Reolink**.
- [ ] Llega una **notificación a todos los iPhone**, con la foto. Si mantienes pulsada la notificación, se ve el vídeo en directo. Al tocarla, se abre el panel del timbre.
- [ ] **Alexa** dice "Están llamando a la puerta".
- [ ] En *HA → Medios → Mis medios → timbre* aparecen un `.jpg` y un `.mp4` con la fecha.
- [ ] Ponte delante del timbre sin llamar: en *Mis medios → timbre* aparece un `persona_….mp4`.
- [ ] Repite la prueba con los datos móviles y la VPN activada: la notificación llega y el vídeo se ve.

## 5. Cómo funciona la retención
- **En el servidor** se guardan las **últimas 100 llamadas**: foto y clip de unos 30 s, en total entre 1 y 2 GB. La llamada 101 borra la más antigua. Para cambiarlo, edita el `101` del `shell_command` en `timbre.yaml`. El número es siempre el máximo de llamadas que quieres guardar más 1.
- **Personas detectadas sin llamar:** se guarda un clip de 20 s y se conservan los **últimos 200**, unos 2–4 GB. Para cambiarlo, edita el `201` del `shell_command`.
- Las llamadas y las personas se cuentan por separado, así que muchas detecciones de personas no borran llamadas.

## 6. Opcional: hablar con quien llama desde HA
HA ya tiene audio bidireccional para Reolink, pero necesita que accedas a HA por **HTTPS**. Sin HTTPS, el micrófono no funciona. Mientras tanto, puedes hablar desde la **app Reolink** cuando estés en casa.

Para activarlo en HA, mejor otro día con calma:
1. *Ajustes → Sistema → Labs* y activa **Two-way audio**.
2. En las opciones de la integración Reolink, elige el protocolo **RTSP**.
3. Activa HTTPS en el acceso remoto a HA.
