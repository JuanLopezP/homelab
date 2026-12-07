# Horario de la calefacción

**Estado:** ✅ En uso

## Qué es

La calefacción va enchufada a un **Shelly** y Home Assistant la enciende todos los días a las 13:30 y la apaga a las 20:00. Si HA se reinicia o el Shelly pierde la WiFi, al volver deja la calefacción como toca según la hora. Si el Shelly no responde tras varios intentos, avisa al móvil.

**Archivo:** [`calefaccion.yaml`](calefaccion.yaml) (paquete de Home Assistant)

## Qué necesitas

- La calefacción (o su enchufe) controlada por un Shelly integrado en HA.
- La app de Home Assistant en el móvil, para el aviso de fallo.

## Cómo se instala

1. Copia `calefaccion.yaml` a `/config/packages/calefaccion.yaml` (con `packages: !include_dir_named packages` dentro de `homeassistant:` en `configuration.yaml`).
2. Cambia `switch.calefaccion` por la entidad de tu Shelly y `mobile_app_<tu_iphone>` por tu móvil.
3. Si quieres otro horario, cambia las horas `initial` de los dos `input_datetime` en el YAML (al reiniciar HA vuelven a esos valores).
4. Herramientas para desarrolladores → YAML → Comprobar configuración y reinicia.

## Cómo funciona

- **Una sola automatización** que decide "¿debería estar encendida ahora?" y la pone así. Salta a las horas de inicio y fin, al arrancar HA y cuando el Shelly vuelve a estar disponible.
- **Hasta 4 intentos**, con 30 s entre uno y otro. Si tras el cuarto no está como debe, avisa al móvil.

## Problemas y soluciones

- **Si la enciendes a mano fuera de horario y justo se reinicia HA, se apagará**, porque al arrancar la deja como toca según la hora.

## Si se rompe

- Si no se enciende, mira en Ajustes → Automatizaciones que "Calefacción: horario" está activa, y en su traza qué pasó.
- Si el Shelly está "no disponible", revisa su WiFi o su alimentación.
