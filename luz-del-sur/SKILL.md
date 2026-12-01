---
name: luz-del-sur
description: Analiza el gasto de luz de una persona a partir de sus recibos de Luz del Sur (Perú). Con el usuario ya logueado en luzdelsur.pe, Claude descarga por Chrome los PDF de los últimos recibos, lee las cifras, y genera una página HTML animada en 3D (three.js) con los insights - cuánto cuesta la luz al día, consumo mes a mes, qué parte del recibo es energía, cómo se mueve la tarifa y cuánto se fue en cortes, reconexiones e intereses. Úsalo cuando el usuario mencione su recibo de luz, Luz del Sur, cuánto gasta o consume de luz, o analizar sus recibos de electricidad.
---

# Luz del Sur: tu luz en números

Responde en español simple. El resultado es una página animada en `~/LuzDelSur/reporte.html` y un resumen corto en el chat.

Carpeta de trabajo del usuario (nunca dentro de la carpeta del skill):

```
~/LuzDelSur/
  recibos/      PDF descargados (MAY26.pdf, JUN26.pdf, …)
  datos.json    cifras transcritas de los recibos
  reporte.html  la página animada
```

## Reglas inquebrantables

- **DNI y datos de acceso:** Claude nunca escribe el n° de documento, el n° de suministro, nombres ni contraseñas en el portal. Si el portal pide identificarse, el usuario lo llena y avisa.
- **Solo lectura:** en el portal solo se navega y se descargan recibos. No pagar, no afiliar al recibo digital, no pedir cambio de nombre, no enviar correos, no actualizar datos.
- **No inventar cifras.** Todo número sale de un recibo leído. Si una cifra no se lee bien, ampliar la imagen o preguntarle al usuario; nunca completar por estimación.
- **Privacidad:** `datos.json` y el reporte no llevan nombre, dirección, n° de suministro ni n° de recibo. Si el usuario va a publicar capturas del portal o de los PDF, recordarle tapar suministro y dirección.
- **No afirmar causas** que el recibo no dice (por qué subió el consumo, qué equipo fue). Se puede preguntar o plantear como hipótesis.

## 1. Entrar al portal

Cargar las herramientas de Chrome en una sola ToolSearch (tabs_context, tabs_create, navigate, computer, find, get_page_text, read_network_requests, javascript_tool, browser_batch). Abrir en una pestaña nueva:

`https://www.luzdelsur.pe/es/InformacionGuardada/RecibosPagosAnteriores`

- **Si redirige a `/es/Home`:** no hay sesión. Decirle al usuario que entre a "Ver mis recibos anteriores", llene él mismo el formulario (suministro, documento, nombres) y avise. No tocar esos campos.
- **Aviso "¡Actualiza los datos de tu suministro!":** cerrarlo con "Hacerlo en otro momento". Nunca "Realizar mi cambio de nombre".
- **Varios suministros:** si el selector "Escoge tu número de suministro" tiene más de uno, preguntar cuál analizar.

## 2. Descargar los recibos

1. Clic en la pestaña **"Mis recibos anteriores"**. Aparece la tabla "Detalle de mis recibos" (fecha de facturación, vencimiento, total a pagar) con un ícono de descarga por fila.
2. Por defecto muestra **"Últimos 6 meses"**. Los titulares con datos actualizados también tienen "Seleccionar por años"; esa vista no está documentada: si está habilitada y el usuario quiere más meses, leer la pantalla antes de usarla. Con 6 recibos el análisis ya funciona; con 12 se ve la estacionalidad.
3. Decirle al usuario qué se va a descargar ("6 recibos PDF de luzdelsur.pe, unos 270 KB cada uno") y descargar **uno por uno, con 8 segundos de espera entre clics**. Con menos espera el portal ignora los clics siguientes.
4. Los archivos llegan a la carpeta de descargas del navegador con nombre `MESAA.pdf` (`OCT26.pdf`, `SEP26.pdf`, `AGO26.pdf`…). Verificar con `ls -t` que llegaron todos; si falta uno, repetir solo ese clic.
5. Moverlos a `~/LuzDelSur/recibos/`.

No usar el ícono de descarga del encabezado de la tabla ni "Enviar a mi correo".

## 3. Leer los recibos

Los PDF son **una imagen escaneada**: no tienen texto que extraer. Leerlos visualmente:

- Probar primero con Read directo sobre el PDF.
- Si no se ve nítido y hay poppler: `pdftoppm -r 110 -png recibo.pdf salida` y Read sobre el PNG (subir a `-r 150` si un número es dudoso). Guardar las imágenes en el scratchpad, no en la carpeta del usuario.
- Si nada funciona, pedirle al usuario capturas de pantalla de cada recibo.

De cada recibo se toma solo lo del **mes facturado**:

| Dato | Dónde está |
|---|---|
| Mes | "MES FACTURADO OCTUBRE 2026" |
| Fechas | "Última lectura" y "Lectura anterior" |
| kWh | "Energía a facturar (kWh)" |
| Precio | "Precio kWh (S/)" |
| Conceptos | cada línea de la columna "Descripción / Importe", desde "Consumo de energía" hasta la línea anterior a **TOTAL DEL MES** |
| Total | "TOTAL DEL MES" |

**Se ignora todo lo que está debajo de TOTAL DEL MES**: ajustes de redondeo, notas de débito, "Deuda vencida" y "TOTAL A PAGAR". El total a pagar mezcla deuda de meses anteriores y no sirve para medir el gasto. Tampoco se transcriben las líneas SUBTOTAL ni TOTAL DEL MES como conceptos.

## 4. Escribir `datos.json`

```json
{
  "empresa": "Luz del Sur",
  "tarifa": "BT5B Residencial",
  "recibos": [
    {
      "mes": "2026-10",
      "desde": "2026-09-28",
      "hasta": "2026-10-28",
      "kwh": 150.0,
      "precio_kwh": 0.6400,
      "total_mes": 124.13,
      "conceptos": [
        {"nombre": "Consumo de energía", "importe": 96.00, "afecto_igv": true},
        {"nombre": "Cargo Fijo", "importe": 2.30, "afecto_igv": true},
        {"nombre": "Alumbrado Público", "importe": 5.50, "afecto_igv": true},
        {"nombre": "IGV", "importe": 18.68, "afecto_igv": false},
        {"nombre": "Electrificación Rural (Ley N° 28749)", "importe": 1.65, "afecto_igv": false}
      ]
    }
  ]
}
```

- `desde` = lectura anterior, `hasta` = última lectura, en formato AAAA-MM-DD.
- `nombre`: tal como sale en el recibo. La página clasifica por el nombre (energía, IGV, cargos fijos, pagos tardíos, otros), así que no hay que renombrar ni agrupar.
- `afecto_igv`: `true` si la línea está **encima** de SUBTOTAL, `false` si está debajo (IGV, electrificación rural, interés moratorio, compensaciones).
- Importes negativos (compensaciones) van con su signo.
- El ejemplo usa cifras inventadas; transcribir **todas** las líneas de cada recibo real.

## 5. Generar la página

1. Copiar `~/.claude/skills/luz-del-sur/assets/reporte.html` a `~/LuzDelSur/reporte.html`.
2. En la copia, reemplazar el texto `__DATOS__` (aparece una sola vez) por el contenido de `datos.json`. No cambiar nada más: **todos los cálculos los hace la página**, así las cifras del chat y las de la animación son las mismas.
3. Servirla en local (la extensión de Chrome no abre `file://`), en segundo plano:
   ```bash
   python3 -m http.server 8766 --bind 127.0.0.1 --directory ~/LuzDelSur
   ```
   y abrir `http://127.0.0.1:8766/reporte.html` en una pestaña nueva.
   Sin Python: abrir el archivo con `xdg-open` / `open` / `start` para que el usuario lo vea, y pedirle que copie el bloque "Resumen" del final de la página.
4. Leer la sección **Resumen** con get_page_text. De ahí salen todas las cifras que se dicen en el chat.
5. **Revisar los avisos:** si el resumen trae líneas "Revisar <mes>: …", un recibo quedó mal transcrito (los conceptos no suman el total, o kWh × precio no da la energía). Volver a leer ese recibo, corregir `datos.json` y regenerar. No entregar el reporte con avisos sin decirlo.
6. Detener el servidor (TaskStop) al terminar la sesión. El archivo queda en `~/LuzDelSur/reporte.html` y se abre con doble clic.

La página necesita internet para la animación (carga three.js, sus efectos de post-proceso, GSAP y la tipografía desde CDN); sin conexión solo se ve el resumen. Controles: clic o → avanza, ← retrocede, espacio pausa. Se adapta a vertical 9:16 para grabarla en formato reel.

La animación es de estilo cinematográfico: los recibos caen sobre una mesa, un foco se enciende con el costo por día, las barras salen de los recibos y los cargos se apilan como monedas. Los recibos en pantalla se dibujan con los conceptos y montos de `datos.json`, sin logo ni datos personales. Si el equipo no llega a unos 45 fps, la página baja efectos sola (desenfoque, resolución, sombras); no hay que tocar nada.

No editar la plantilla para "arreglar" un dato: si algo se ve mal, el problema está en `datos.json`.

## 6. Contarlo en el chat

Corto, con la cifra principal primero:

1. **Cuánto cuesta la luz al día** (total facturado ÷ días) y el promedio mensual.
2. Tabla mes a mes: kWh, precio, energía, total del mes, S/ por día.
3. Tres o cuatro hallazgos, los que apliquen: mes pico contra mes más bajo, cuánto de cada S/ 100 es energía, variación de la tarifa y costo de cada kWh adicional, y lo pagado por cortes, reconexiones e intereses.
4. Dónde quedó el reporte y los PDF.

Avisar de los límites: cuántos meses se pudieron ver y cualquier mes atípico (por ejemplo, consumo muy bajo en un mes con corte de servicio).

## Cómo calcula la página (para explicar, no para recalcular)

- **Gasto por día:** suma de "total del mes" ÷ suma de días entre lecturas.
- **De cada S/ 100:** reparto de los conceptos en energía, IGV, cargos fijos y alumbrado, otros, y pagos tardíos.
- **Pagos tardíos:** corte, reconexión e intereses. A los que están encima del subtotal se les suma su 18% de IGV, y ese IGV se descuenta del grupo IGV.
- **Costo de cada kWh adicional:** precio del último recibo × 1.18, más la electrificación rural por kWh.
- **Tarifa:** variación del precio del kWh entre el primer y el último recibo.

## Otras empresas

El skill está probado solo con recibos residenciales BT5B de Luz del Sur. Para otra distribuidora (Pluz/Enel, Electrocentro, etc.) el paso 1 y 2 no aplican, pero si el usuario entrega sus PDF o capturas, los pasos 3 a 6 funcionan igual: cambiar `empresa` en `datos.json` y avisar que el formato del recibo no está verificado.
