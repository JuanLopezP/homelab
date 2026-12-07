# Aire acondicionado Gree

**Estado:** ✅ En uso

## Qué es

El aire acondicionado Gree (WiFi) controlado desde Home Assistant en local, con su termostato en el panel del móvil, un sensor de "Temperatura interior" y control por voz con Alexa a través del puente Matter.

## Qué necesitas

- Un aire Gree (o compatible con la app Gree+ / EWPE Smart) ya conectado a la WiFi de casa con su app.
- Una IP fija para el aire (reserva DHCP en el router).
- Home Assistant que vea la red local directamente: en Docker, con `network_mode: host`.
- Opcional: el puente Matter para Alexa (ver [Servidor](../servidor/)).

## Cómo se instala

### 1. Comprueba que el aire responde

Desde el servidor:

```bash
ping <IP_AIRE>
```

La integración busca el aire enviando un paquete de "scan" por UDP (puerto 7000) a toda la red. Si HA está en Docker **sin** `network_mode: host`, ese paquete no sale del contenedor y el aire no aparece nunca.

### 2. Añade la integración

1. Ajustes → Dispositivos y servicios → **Añadir integración** → **Gree Climate** → Enviar.
2. No pide IP: busca el aire sola. Ten el aire enchufado (no hace falta que esté encendido).
3. El aire aparece como una entidad `climate.*` con modos frío, calor, deshumidificar, ventilador y auto.

### 3. Sensor de temperatura interior

El aire mide la temperatura de la habitación, pero solo como atributo. Para tenerla como sensor (y poder usarla en gráficas o automatizaciones), crea un ayudante de plantilla:

Ajustes → Dispositivos y servicios → Ayudantes → **Crear ayudante** → Plantilla → Sensor:

- Nombre: `Temperatura interior`
- Plantilla: `{{ state_attr('climate.<TU_AIRE>', 'current_temperature') }}`
- Unidad: `°C` · Clase de dispositivo: temperatura · Clase de estado: medición

No hace falta reiniciar.

### 4. Panel del móvil

Añade una tarjeta **Termostato** con la entidad del aire y una tarjeta de entidad con "Temperatura interior".

### 5. Alexa

1. En el puente Matter, incluye la entidad `climate.<TU_AIRE>` (sin re-emparejar el puente).
2. En la app de Alexa suele aparecer solo en un par de minutos. Si no: Dispositivos → + → Añadir dispositivo → Otro → **Detectar dispositivos**.
3. Ya puedes decir "Alexa, pon el aire a 23 grados".

## Problemas y soluciones

- **La integración no encontraba el aire.** Antes de tocar nada, se comprobó desde el servidor y desde dentro del contenedor de HA que el aire respondía al ping y al paquete de "scan" de Gree. Con eso confirmado, añadir "Gree Climate" desde la interfaz funcionó a la primera.
- **Alexa no da la temperatura del Echo a HA**, así que la temperatura interior sale del propio aire. Va en grados enteros y mide junto a la máquina.

## Si se rompe

- Comprueba que el aire sigue en la WiFi y con la misma IP.
- Si la entidad sale "no disponible", recarga la integración (tres puntos → Recargar).
- Si quieres ver el error, activa el registro de depuración de la integración Gree (tres puntos → Activar registro de depuración), reprodúcelo y descarga el log.
- Si desaparece de Alexa, vuelve a "Detectar dispositivos". **No vuelvas a emparejar el puente.**
