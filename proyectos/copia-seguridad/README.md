# Copia de seguridad del server

**Estado:** ✅ En uso

## Qué es

Copia manual, cada dos semanas, del server a un disco externo USB (WD Elements de 2 TB). Todo se guarda en la carpeta `Backup-Server` del disco, sin tocar nada más de lo que haya en él.

## Qué copia

- Fotos de Immich → `Backup-Server/immich-library/`
- Base de datos de Immich (un archivo por fecha) → `Backup-Server/immich-db-AAAA-MM-DD.sql.gz`
- `docker-compose.yml` y `.env` de Immich → `Backup-Server/immich-app/`
- Configuración de Home Assistant → `Backup-Server/homeassistant-config/`
- Puente Matter (emparejamiento con Alexa), carpeta de medios, `compose.yaml` y `.env` de HA → `Backup-Server/homeassistant-extra/`
- Fecha de la última copia → `Backup-Server/ultima-copia.txt`

> El disco contiene los `.env` con contraseñas: guárdalo en un sitio seguro.

## Qué necesitas

- Un disco externo formateado en NTFS (también se puede leer desde Windows).
- El script de copia en el server: `/usr/local/bin/backup-elements.sh`.
- Acceso SSH al server.

## Cómo se hace

1. Enchufa el disco al server.
2. Desde otro ordenador, entra al server por SSH:

   ```
   ssh <usuario>@<servidor>
   ```

3. Pega este comando (te pedirá la contraseña del server):

   ```
   sudo mount -t ntfs3 -o rw,noatime /dev/sda1 /mnt/elements && sudo /usr/local/bin/backup-elements.sh; sudo umount /mnt/elements && echo DESMONTADO_OK
   ```

4. Cuando veas `Copia OK` y `DESMONTADO_OK`, ya puedes desenchufar el disco.

## Problemas y soluciones

- **"Disco no montado, no copio":** el disco no se montó. Comprueba que está enchufado (`lsblk` debe mostrar `sda1` de 1,8T).
- **`mount` dice que el disco está sucio o solo deja leer:** conéctalo a Windows, deja que lo revise y expúlsalo con "Quitar hardware de forma segura".
- **Nunca desenchufes el disco** sin haber visto `DESMONTADO_OK`.

## Si se rompe el server

La copia tiene todo lo necesario para volver a montar Immich y Home Assistant (carpetas, `compose`, `.env` y base de datos), y el puente Matter conserva el emparejamiento con Alexa.

> Pendiente: documentar la restauración paso a paso.
