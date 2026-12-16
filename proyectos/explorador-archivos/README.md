# Explorador de archivos (File Browser)

**Estado:** ✅ En uso

## Qué es

Una web para navegar por el disco externo conectado al server, ver los vídeos y fotos en el navegador y descargarlos desde cualquier sitio, también desde el móvil. La monté para recuperar unos vídeos del disco sin tener que estar en casa.

Está pensada para ser segura sin complicarse:

- **Solo lectura:** el disco entra en el contenedor sin permiso de escritura, así que desde la web no se puede borrar ni cambiar nada.
- **No sale a internet:** el contenedor solo escucha dentro del propio server, y se publica únicamente dentro de la VPN.

**Archivos:** [`compose.yaml`](compose.yaml)

## Qué necesitas

- El server con Docker.
- El disco externo montado en `/mnt` (por ejemplo `/mnt/elements`).
- La VPN de casa (Tailscale) instalada en el server y en el equipo desde el que entras.

## Cómo se instala

1. Crea la carpeta del proyecto y sus carpetas de datos (base de datos de usuarios y ajustes):

   ```
   mkdir -p /srv/docker/filebrowser/database /srv/docker/filebrowser/config
   ```

2. Copia [`compose.yaml`](compose.yaml) dentro de `/srv/docker/filebrowser/` y cambia `<PUERTO_LOCAL>` por un puerto libre. Lo importante del fichero:
   - `127.0.0.1:<PUERTO_LOCAL>:80`: el puerto solo se abre para el propio server, ni la red de casa ni internet lo ven.
   - `read_only: true`: todo `/mnt` se ve en solo lectura.
   - `propagation: rslave`: si desmontas el disco y lo vuelves a montar, la web lo vuelve a ver sin reiniciar el contenedor.

3. Arranca el contenedor:

   ```
   cd /srv/docker/filebrowser
   docker compose up -d
   ```

4. La primera vez, File Browser crea el usuario `admin` con una contraseña aleatoria y la escribe en el log:

   ```
   docker logs filebrowser 2>&1 | grep -i password
   ```

5. Publícalo solo dentro de la VPN con `tailscale serve`, que hace de puerta con HTTPS para los equipos de la tailnet:

   ```
   sudo tailscale serve --bg --https=<PUERTO_VPN> http://127.0.0.1:<PUERTO_LOCAL>
   ```

   Comprueba con `tailscale serve status` que sale como **tailnet only**.

6. Entra desde el navegador con la VPN activa (`https://<nombre-del-server>:<PUERTO_VPN>`), inicia sesión como `admin` y **cambia la contraseña enseguida** en Ajustes → Perfil.

## Problemas y soluciones

- **Problema:** las guías antiguas dicen que la contraseña es `admin`/`admin` y no funciona.
  **Solución:** las versiones nuevas generan una aleatoria en el primer arranque; está en el log (paso 4).
- **Problema:** no publicar la web en un puerto que tenga Funnel activado, porque Funnel sí la abriría a internet.
  **Solución:** usar con `tailscale serve` un puerto que no admita Funnel (Funnel solo funciona en 443, 8443 y 10000).
- **Aviso:** el proyecto File Browser se archivó en septiembre de 2026 y ya no recibe parches de seguridad. Al estar solo en la VPN y en solo lectura el riesgo es bajo, pero la alternativa mantenida es FileBrowser Quantum.

## Si se rompe

- **La web no carga:** mira que el contenedor esté en marcha con `docker ps --filter name=filebrowser` y, si no, `docker compose up -d` en su carpeta.
- **La carpeta del disco sale vacía:** el disco no está montado. Móntalo y recarga la página.
- **No llega desde fuera:** revisa que la VPN esté activa en tu equipo y que `tailscale serve status` siga mostrando la regla.
- **Olvidé la contraseña:** para el contenedor y cámbiala con la propia herramienta:

  ```
  docker compose stop
  docker compose run --rm filebrowser users update admin --password '<NUEVA>'
  docker compose up -d
  ```

- **Quitarlo del todo:** `sudo tailscale serve --https=<PUERTO_VPN> off` y `docker compose down` en su carpeta.
