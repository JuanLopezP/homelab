# Impresora 3D: recuperar la Ender 3 S1 con firmware fiable

**Estado:** ✅ En uso · No es domótica, pero forma parte del homelab.

## Por qué fallaba (lo más probable)
1. **Build equivocado o mezclado.** Un firmware compilado para la Ender 3 V2 o para el otro chip (F103 vs F401) hace que el CR Touch, la malla y el sensor de filamento se comporten raro (pines y parámetros distintos).
2. **EEPROM con parámetros viejos.** Al cambiar de firmware, los valores guardados del anterior siguen ahí si no se resetea.
3. **La malla "se borra".** En Marlin, cada `G28` (home) **desactiva** la malla. Si el G-code de inicio del slicer no tiene `M420 S1` después de `G28`, la impresora imprime sin compensación aunque la malla esté guardada. Y si no se hace `M500`, la malla se pierde al apagar.

## Paso 0. Identificar el chip de la placa (imprescindible)
- Apaga y desenchufa. Quita la tapa inferior (debajo de la cama) o lateral según tu unidad.
- En la placa (CR-FDM-v24S1_301) mira el chip grande cuadrado: pone **STM32F103** o **STM32F401** (o GD32F303, que va con el firmware F103).
- Alternativa sin abrir: en la pantalla, menú *Info / About*, a veces sale el chip. Si no, hay que abrir.

## Recomendación: firmware OFICIAL de Creality para la Ender-3 S1
Es lo más simple y lo que menos hay que vigilar: nivelado desde la pantalla, malla y Z offset guardados automáticamente, sensor de filamento configurado de fábrica.
- Descarga: https://www.creality.com/download/creality-ender-3-s1-3d-printer (elige el archivo según el chip: F401 o F103).
- Repo oficial (código): https://github.com/CrealityOfficial/Ender-3S1

**Alternativa avanzada (más funciones, también probada):** Professional Firmware de mriscoc, release `20260106` (enero 2026, la última): https://github.com/mriscoc/Ender3V2S1/releases/latest. Usa SOLO el archivo que empieza por `Ender3S1-F1-...` (chip F103) o `Ender3S1-F4-...` (chip F401), nunca uno `Ender3V2-...`. Wiki: https://github.com/mriscoc/Ender3V2S1/wiki

**Klipper:** se podría usar el server de Home Assistant como host, pero añade complejidad (Moonraker/Mainsail, configs). No encaja con "simple y sin preocuparme". Descartado de momento.

## Paso 1. Preparar la SD
- Tarjeta de 8–32 GB, formateada **FAT32**, tamaño de asignación **4096 bytes**. Vacía.
- **Chip F401 (oficial Creality):** crea una carpeta llamada exactamente `STM32F4_UPDATE` y mete dentro el `.bin`.
- **Chip F103:** el `.bin` en la raíz de la tarjeta.
- Renombra el `.bin` a un nombre que no hayas usado nunca (ej. `fw20261123.bin`). Si el nombre coincide con el último flasheado, la placa lo ignora.

## Paso 2. Flashear la placa
1. Impresora apagada, mete la SD.
2. Enciende. La pantalla se queda en negro o en el logo 10–30 s mientras flashea. No toques nada.
3. Cuando arranque, comprueba en *Info* la nueva versión. Apaga, saca la SD y bórrala (o renombra el `.bin` a `.CUR`).

## Paso 3. Pantalla (solo si se ve mal)
Si los iconos o menús salen descolocados, flashea también la pantalla con la carpeta `DWIN_SET` que viene en el zip del firmware:
1. SD aparte, FAT32 con clúster 4096, solo la carpeta `DWIN_SET` en la raíz.
2. Desmonta la pantalla (tornillos de atrás), mete la SD en la ranura trasera de la pantalla, enciende. Se pone azul/naranja y cuando acabe, apaga y saca la SD.
Si la pantalla se ve bien con el firmware nuevo, no hace falta.

## Paso 4. Resetear la EEPROM (limpia los parámetros viejos)
Por pantalla: *Control > Restaurar ajustes de fábrica* y luego *Guardar*. O por G-code (USB con Pronterface/OctoPrint, o un archivo .gcode en la SD):
```
M502   ; carga los valores por defecto del firmware nuevo
M500   ; los guarda en la EEPROM
M501   ; los relee
```

## Paso 5. Z offset
1. Calienta (cama 60 °C, boquilla 200 °C) para medir en condiciones reales.
2. *Prepare > Auto Home*.
3. *Z offset*: baja en pasos de 0,05 con un folio bajo la boquilla hasta que roce con un poco de resistencia (suele quedar entre -1,5 y -3,0).
4. Guarda (en el oficial se guarda al salir; si no, `M500`).

## Paso 6. Autonivelado y guardar la malla
Con la cama a 60 °C:
- Pantalla: *Level / Auto Leveling*. Espera a que termine los 16 (4x4) o 25 puntos.
- O por G-code: `G28`, `G29`, `M500`.
Después de nivelar, **siempre `M500`** (el oficial lo hace solo al acabar).
Opcional: si la malla muestra diferencias > 0,5 mm entre esquinas, ajusta primero las ruedas de la cama a mano y vuelve a nivelar.

## Paso 7. G-code de inicio del slicer (Cura / Orca / Prusa)
Sustituye el inicio por esto (los nombres de variables son de Cura; en Orca/Prusa son `[bed_temperature_initial_layer]` y `[nozzle_temperature_initial_layer]`):
```
M140 S{material_bed_temperature_layer_0}   ; calentar cama
M104 S150                                  ; precalentar boquilla sin gotear
M190 S{material_bed_temperature_layer_0}   ; esperar cama
G28                                        ; home (esto apaga la malla)
M420 S1 Z10                                ; VUELVE A ACTIVAR la malla guardada
M109 S{material_print_temperature_layer_0} ; esperar boquilla
G92 E0
G1 Z2.0 F3000
G1 X0.1 Y20 Z0.3 F5000
G1 X0.1 Y200 Z0.3 F1500 E15                ; línea de purga
G1 X0.4 Y200 Z0.3 F5000
G1 X0.4 Y20 Z0.3 F1500 E30
G92 E0
G1 Z2.0 F3000
```
Así la impresora usa la malla guardada sin que tengas que nivelar antes de cada pieza. Repite el autonivelado solo si mueves la impresora o cambias la cama.

## Paso 8. Sensor de filamento
- Activar y guardar: `M412 S1` y `M500` (o en pantalla *Control > Filament runout: ON*).
- Prueba: sin filamento, `M119` debe decir `filament: TRIGGERED`; con filamento, `open`. Si sale al revés, el firmware no es el correcto para tu placa (o con mriscoc, cambia *Runout active state* HIGH/LOW en el menú).
- Si lo vuelve loco en mitad de impresión y no te interesa: `M412 S0`, `M500` y listo.

## Comprobación final
- `M503` muestra todo lo guardado: busca `M851` (Z offset), `M420 S1` y la tabla de malla.
- Imprime un cuadrado de primera capa de 100x100 mm. Si es uniforme en toda la cama, ya está.

---

# Mi caso: placa CR-FDM-v24S1 con chip STM32F401 (RCT6) → mriscoc Ender3S1-F4

Confirmado por las fotos de la placa: **STM32F401**.

## Archivo exacto
- Release **20260106** (última, enero 2026): https://github.com/mriscoc/Ender3V2S1/releases/tag/20260106
- Descarga solo: **`Ender3S1-F4-20260106.bin`** (178 KB).
  SHA-256: `38484234b94bdf467ea02cca43ea620947a3ef7d72b96e4ac0d367acc8ece4dd`
- Es una versión UBL recortada por tamaño de memoria (sin recuperación tras corte de luz y alguna opción menor). Lo demás está.
- Guía oficial de instalación: https://github.com/mriscoc/Ender3V2S1/wiki/How-to-install-the-firmware

## Qué ganas frente al oficial
- Asistente de **tramming**: el CR Touch mide las 4 esquinas y te dice cuánto girar cada rueda.
- **Visor y editor de malla** en la pantalla.
- **Autotune de temperatura (MPC/PID)** desde el menú.
- Z offset ajustable en vivo durante la primera capa, y se guarda.
- Sensor de filamento configurable desde el menú.

## Aviso honesto
La wiki dice que **algunas placas F4 tienen problemas con el CR Touch** en este firmware. Si tras flashear el CR Touch falla (no despliega, da error al hacer home o mallas absurdas), no pierdas tiempo: vuelve al **firmware oficial de Creality para F401** (sección de arriba) y sigue los mismos pasos de EEPROM, malla y G-code de inicio.

## Pasos
1. **SD**: µSD de 16 GB o menos, **MBR + FAT32 + clúster 4096**, vacía.
2. Renombra el archivo a algo corto y nuevo, p. ej. `F426.bin`, y cópialo **a la raíz**.
3. Impresora apagada → mete la SD → enciende. Pantalla en negro unos 15–30 s. Espera a que arranque.
4. **En mi placa es obligatorio (comprobado el 6/12/2026):** en la raíz NO lo coge. **Si arranca con el firmware viejo** (lo ignoró): crea la carpeta `STM32F4_UPDATE` en la raíz, mete el `.bin` dentro con otro nombre nuevo (`F427.bin`) y repite.
5. Comprueba la versión en *Info*. Saca la SD y borra el `.bin`.
6. **Pantalla**: no hace falta flashearla (la wiki dice que no es obligatorio con los iconos de serie). Solo si ves iconos rotos.
7. **Reset EEPROM** (imprescindible): `M502` y luego `M500` (o *Control > Reset settings / Restore defaults* + *Store settings*; si no aparece, imprime un `reset.gcode` con esas dos líneas).
8. **Z offset**: cama 60 °C / boquilla 200 °C, *Auto Home*, ajusta *Probe Z offset* con un folio. *Store settings*.
9. **Tramming**: *Level > Tramming wizard*, ajusta las ruedas hasta < 0,05 mm de diferencia.
10. **Malla**: con la cama caliente, *Level > Mesh > Level bed* (equivale a `G29 P1`). Al terminar, *Save mesh* y *Store settings* (o `G29 S0` + `M500`).
11. **G-code de inicio**: usa el del Paso 7 de arriba (`G28` y después `M420 S1 Z10`). **No pongas `M501`** en el G-code de inicio: con UBL deja la malla a cero. Si tenías `G29` después de `G28`, quítalo.
12. **Sensor de filamento**: *Advanced > Filament settings*: *Runout* ON. Prueba con `M119` con y sin filamento; si sale al revés, cambia *Runout active state* (HIGH/LOW). *Store settings*.
13. Prueba: cuadrado de primera capa 100x100. Si es uniforme, listo; si no, ajusta Z offset en vivo durante la primera capa y guarda.

---

# OrcaSlicer para la Ender 3 S1

1. **Perfil de impresora**: usa el que trae Orca. *Añadir impresora > Creality > Creality Ender-3 S1 0.4 nozzle*. Ya trae bien la cama (220x220), la altura y los límites.
2. **G-code de inicio** (*Ajustes de la impresora > G-Code de la máquina*): **deja el que trae Orca** (usa `M83`, extrusión relativa) y añade solo una línea justo después de `G28`:
```
G28 ; home all axis
M420 S1 Z10 ; activa la malla guardada
G1 Z50 F240
```
   Nada de `G29` ni `M501`. Guarda el perfil con el disquete (p. ej. `Ender-3 S1 casa`).
   (El G-code del Paso 7 de arriba es para slicers con extrusión absoluta; no lo uses en Orca.)
3. **Filamento**: perfil *Generic PLA*. Cama 60 °C, boquilla 200–210 °C.
4. **Retracción** (extrusor directo): 0,8 mm a 40 mm/s. Ajusta con *Calibración > Prueba de retracción* si hay hilos.
5. **Calibraciones de Orca**, en este orden y una sola vez por cada filamento: *Temperatura* → *Flujo (Pass 1 y 2)* → *Retracción*. Sáltate *Pressure Advance*: la versión F4 pública del firmware no trae Linear Advance.
6. **Velocidades**: los valores del perfil de Orca valen. Si ves fantasmas en las paredes, baja la velocidad de pared exterior a 60 mm/s.
