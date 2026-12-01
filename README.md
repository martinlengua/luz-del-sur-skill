# luz-del-sur

Un skill de Claude Code que entra a tu cuenta de Luz del Sur, descarga tus últimos recibos y te dice en qué se te va la plata: cuánto te cuesta la luz al día, cómo se mueve tu consumo mes a mes, qué parte del recibo es realmente energía y cuánto pagaste por cortes, reconexiones e intereses.

El resultado es una página animada en 3D, lista para verla en vertical, más un resumen con las cifras mes a mes.

Hecho por [@martinenlasnubes](https://www.instagram.com/martinenlasnubes).

## Qué necesitas

- [Claude Code](https://claude.com/claude-code) con la extensión Claude in Chrome.
- Tu sesión iniciada en [luzdelsur.pe](https://www.luzdelsur.pe).
- Python 3 (para servir la página en local) e internet (la animación carga three.js y GSAP desde un CDN).

## Instalación

```bash
git clone https://github.com/martinlengua/luz-del-sur-skill.git
cp -r luz-del-sur-skill/luz-del-sur ~/.claude/skills/
```

Abre Claude Code y escribe:

```
/luz-del-sur
```

o simplemente: "analiza mis recibos de luz".

## Qué hace

1. Abre "Mis recibos anteriores" en el portal de Luz del Sur.
2. Descarga los PDF de los últimos 6 meses a `~/LuzDelSur/recibos/`.
3. Lee las cifras de cada recibo y las guarda en `~/LuzDelSur/datos.json`.
4. Genera `~/LuzDelSur/reporte.html` con la animación y el resumen.

## Privacidad

- Todo se queda en tu computadora: los PDF, los datos y el reporte.
- Claude no escribe tu DNI, tu número de suministro ni tu nombre en el portal. Si el portal los pide, los pones tú.
- El reporte no incluye tu nombre, dirección ni número de suministro. Si publicas capturas del portal o de los PDF, tapa esos datos.
- En el portal solo se navega y se descargan recibos: no paga, no afilia ni cambia nada.

## Límites

- Probado con recibos residenciales (tarifa BT5B) de Luz del Sur.
- El portal muestra 6 meses si el suministro no tiene los datos del titular actualizados.
- Con recibos de otra distribuidora, el análisis funciona si le das los PDF o capturas, pero el formato no está verificado.
