# Bomba de achique

**Estado:** 🧪 En pruebas (propuesta, todavía sin aplicar)

## Qué es

La bomba de achique tiene su propia boya, así que debe tener corriente **siempre**. Home Assistant no la enciende ni la apaga según la previsión del tiempo: solo la **vigila** y avisa al móvil si pasa algo raro.

Sustituye a tres automatizaciones antiguas ("Bomba achique", "Apagar bomba al terminar lluvia" y "Notificación estado bomba de achique").

**Archivo:** [`bomba.yaml`](bomba.yaml) (paquete de Home Assistant)

## Qué necesitas

- La bomba enchufada a un **Shelly** con medición de consumo, integrado en Home Assistant.
- La app de Home Assistant en el móvil, para recibir los avisos.
- Una entidad de previsión del tiempo (`weather.forecast_casa` o la que tengas).

## Cómo se instala

1. Copia `bomba.yaml` a `/config/packages/bomba.yaml` (crea la carpeta `packages` si no existe y actívala en `configuration.yaml` con `packages: !include_dir_named packages` dentro de `homeassistant:`).
2. Cambia `mobile_app_<tu_iphone>` por el nombre de tu móvil (lo ves en *Herramientas para desarrolladores → Acciones*, buscando `notify.mobile_app_`).
3. Comprueba que los nombres de las entidades del Shelly coinciden (`switch.bomba`, `sensor.bomba_potencia` y los `binary_sensor.bomba_*`). Si no, haz buscar y reemplazar.
4. Desactiva las automatizaciones antiguas de la bomba.
5. *Herramientas para desarrolladores → YAML → Comprobar configuración* y reinicia.

## Qué hace

| Automatización | Cuándo salta |
|---|---|
| Mantener encendida | La bomba lleva 1 minuto apagada (salvo que actives "Bomba en mantenimiento") |
| Achicando agua | Consume más de 50 W durante 20 s (máximo un aviso por hora) |
| Demasiado tiempo | Lleva más de 10 minutos seguidos funcionando: boya atascada o entra mucha agua |
| Shelly desconectado | El Shelly no responde en 10 minutos (WiFi o corte de luz) |
| Protección del Shelly | Salta por temperatura, potencia, tensión o corriente |
| Aviso de lluvia fuerte | Se esperan más de 10 mm en las próximas 6 horas (máximo un aviso cada 12 horas) |

## Problemas y soluciones

- **Antes HA apagaba la bomba cuando dejaba de llover.** Si la previsión fallaba o Internet se caía, la bomba podía quedarse sin corriente justo cuando hacía falta. Por eso ahora siempre tiene corriente y HA solo vigila.

## Si se rompe

- Si vas a manipular la bomba, activa el interruptor **"Bomba en mantenimiento"** para que HA no la vuelva a encender.
- Si HA o el server fallan, la bomba sigue funcionando sola con su boya mientras el Shelly tenga corriente.
