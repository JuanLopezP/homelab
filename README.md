# 🏠 Homelab

Documentación de la domótica y el server de casa: qué hay montado, cómo se instaló y qué hacer si algo se rompe.

La idea es tenerlo todo apuntado para poder rehacerlo si falla algo, y que le sirva a cualquiera que quiera montar algo parecido o tenga un problema similar.

## Qué hay en casa

- **Server** con Docker, siempre encendido.
- **Home Assistant** en un contenedor: el centro de toda la domótica.
- **Puente Matter** que conecta Home Assistant con **Alexa**, para controlar la casa por voz.
- **Immich** en otro contenedor: las fotos, en casa y sin nube.
- **Acceso remoto por VPN** desde fuera de casa.

```
              ┌──────────────── Server (Docker) ────────────────┐
  Alexa ◄──── │  Puente Matter ◄── Home Assistant     Immich    │
              └────────────────────────▲─────────────────▲──────┘
                                       │                 │
          Timbre, cámara, aire, Shelly, inversor... Móvil (VPN)
```

## Proyectos

| Proyecto | Qué hace | Estado |
|---|---|---|
| [Servidor](proyectos/servidor/) | La base: Docker, Home Assistant, puente Matter para Alexa e Immich | ✅ En uso |
| [Copia de seguridad](proyectos/copia-seguridad/) | Copia de Home Assistant e Immich a un disco externo | ✅ En uso |
| [Videoportero](proyectos/videoportero/) | Timbre con cámara que avisa al móvil y a Alexa, y graba en el server sin nube | ✅ En uso |
| [Cámara Imou](proyectos/camara-imou/) | Cámara en local por ONVIF, con giro, avisos con foto y clips | ✅ En uso |
| [Bomba de achique](proyectos/bomba-achique/) | Vigila la bomba y avisa si se apaga, trabaja demasiado o viene lluvia fuerte | ✅ En uso |
| [Inversor solar](proyectos/inversor-solar/) | Lee el inversor Huawei en local para el panel de Energía | ✅ En uso |
| [Aire acondicionado Gree](proyectos/aire-gree/) | El aire en HA, en el panel del móvil y por voz con Alexa | ✅ En uso |
| [Calefacción](proyectos/calefaccion/) | Horario diario con un Shelly, a prueba de reinicios | ✅ En uso |
| [Impresora 3D](proyectos/impresora-3d/) | Recuperar la Ender 3 S1 con un firmware fiable | ✅ En uso |

**Próximamente:** presencia del iPhone en casa.

**Estados:** ✅ En uso · 🧪 En pruebas · 💡 Idea

## Cómo está organizado

```
homelab/
├── README.md        Esta página
├── LICENSE          Licencia MIT
├── plantilla.md     El guion que sigue cada proyecto
└── proyectos/       Una carpeta por proyecto, con su README y sus archivos
```

Para añadir un proyecto nuevo: crea su carpeta en `proyectos/`, copia dentro `plantilla.md` como `README.md`, rellénalo y añádelo a la tabla de arriba.

## Privacidad

Aquí no hay IPs, contraseñas, tokens, dominios, puertos, nombres de WiFi ni detalles de la red o la VPN. Donde hace falta un dato así aparece un marcador entre `< >`, por ejemplo `<IP_SERVER>`: sustitúyelo por el tuyo.

## Licencia

[MIT](LICENSE): puedes usar, copiar y adaptar todo lo que hay aquí, citando la fuente. Sin garantías: revisa cada paso antes de aplicarlo en tu casa, sobre todo lo que tenga que ver con electricidad.
