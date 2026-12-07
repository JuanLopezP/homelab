# Inversor solar en local

**Estado:** ✅ En uso

## Qué es

Home Assistant lee el inversor **Huawei SUN2000** directamente por la WiFi de casa, sin pasar por la nube de FusionSolar. Los datos se actualizan cada 30 segundos e incluyen el inversor y el contador.

Con esos datos funcionan el **panel de Energía** de HA y una sección "Solar" en el panel del móvil con producción, consumo y exportación, más una gráfica de barras por hora del día de hoy (la tarjeta nativa `energy-usage-graph`, sin instalar nada).

## Qué necesitas

- Inversor Huawei SUN2000 conectado a la WiFi de casa.
- App **FusionSolar** y la contraseña de **instalador** del inversor (si no la tienes, mira el reset más abajo).
- La opción **O&M local** activada en el inversor.
- La integración **Huawei Solar** ([wlcrs/huawei_solar](https://github.com/wlcrs/huawei_solar)) en Home Assistant, instalada desde HACS.
- Una IP fija para el inversor (reserva DHCP en el router).

## Cómo se instala

1. Activa **O&M local** en el inversor (pasos más abajo).
2. Reserva una IP fija para el inversor en el router.
3. Haz una copia de seguridad de HA.
4. Instala **Huawei Solar** desde HACS y añade la integración con `<IP_INVERSOR>`.
5. Configura el panel de Energía con los sensores de producción, compra y exportación.

## Reset de contraseña del inversor y acceso local

Objetivo: poner una contraseña nueva de instalador y activar "O&M local" para que HA pueda leer el inversor.

### Regla de oro
Dentro de la cuenta de instalador, toca **solo** "Conexión al router" y "O&M local". Nada de parámetros de red, potencia ni limitación de vertido.

### Antes de empezar
- De día, con el sol dando en las placas (mejor a mediodía).
- App FusionSolar actualizada y el móvil junto al inversor.
- Nombre y contraseña de la WiFi a la que está conectado el inversor.
- Ten localizados el magnetotérmico de las placas (AC, en el cuadro) y la rueda DC del inversor. Si hay batería, también su interruptor.
- Opcional: haz capturas de la app con los datos actuales.

### 1. Secuencia de reset (todo en menos de 4 minutos)
0. Comprueba que el inversor lleva más de 3 minutos con la luz verde fija o parpadeando lento.
1. Apaga AC y DC (y la batería, si la hay). Espera a que se apaguen todas las luces.
2. Enciende AC y DC. Espera unos 90 segundos, hasta que la luz verde parpadee lento.
3. Apaga AC y DC. Espera a que se apaguen todas las luces.
4. Enciende AC y DC. Espera a que las luces parpadeen y se apaguen unos 30 segundos después.

### 2. Nueva contraseña (tienes 10 minutos)
- Cuando la luz verde parpadee lento: app > Yo > Puesta en servicio del dispositivo > conéctate a la WiFi del inversor (`SUN2000-<número de serie>`) con la clave de la pegatina.
- Inicia sesión como Instalador. Te pedirá crear una contraseña nueva: **apúntala en un gestor de contraseñas**.
- Si no haces nada en esos 10 minutos, el inversor se queda como estaba y puedes repetirlo.

### 3. Ajustes (solo estos)
- Configuración > Configuración de comunicación > **Conexión al router**: comprueba que está conectado a tu WiFi. Si no, elige la red y pon su contraseña.
- En esa misma pantalla: activa **O&M local**. Si no se queda activado, repítelo.
- **Sistema de gestión**: comprueba que pone conectado. Si no, deja el valor por defecto.

### 4. Comprobar
- En unos 10 minutos, la app vuelve a recibir datos.

Fuente: FAQ oficial de Huawei SUN2000-L1, "Resetting Password": https://solar.huawei.com/au/products/SUN2000-5-6KTL-L1/faq/

## Problemas y soluciones

- **Antes HA leía FusionSolar en modo "kiosco"** (el enlace público de la planta), que Huawei solo actualiza cada 30 minutos. Con eso no se pueden tomar decisiones de consumo (por ejemplo, encender el termo con el excedente). Leyendo el inversor en local se pasa a datos cada 30 segundos.
- **El instalador no daba la contraseña de instalador.** No hace falta: el reset de arriba es el procedimiento oficial de Huawei y se hace desde la app, al lado del inversor.
- **La tarjeta de gráficas apexcharts está archivada** por su autor (sin arreglos futuros), así que se usa la gráfica nativa de HA, que no se rompe con las actualizaciones.
- **Las estadísticas por hora solo existen desde que se instala la integración**: el primer día la gráfica sale incompleta.

## Si se rompe

- Si HA deja de recibir datos, comprueba que el inversor sigue en la WiFi y con la misma IP, y que "O&M local" sigue activado.
- Si has perdido la contraseña de instalador, repite el reset de arriba.
