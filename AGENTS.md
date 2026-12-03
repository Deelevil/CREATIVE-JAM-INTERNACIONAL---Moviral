# AGENTS.md

## Proyecto
Moviral: prototipo del hackatón Creative Jam Internacional. Movilidad rural:
vecinos con coche llevan a personas de las aldeas al hospital, la farmacia o el mercado.
Es una demo: no hay backend, pagos ni viajes reales. Todo vive en la memoria del navegador.

## Archivos
- `index.html`: solo redirige a `MOVIRAL-app.html`. Es la URL del QR de la presentación:
  no le añadas contenido ni cambies a dónde redirige.
- `Moviral-web.html`: web de demostración (login de prueba, pedir y ofrecer viaje,
  mis viajes, bonos). Idiomas es, gl, pt y en en el objeto `T` del script.
- `MOVIRAL-app.html`: prototipo móvil sencillo (pasajero y conductor). Idiomas pt y es
  en el objeto `dict`; el texto base es el portugués.
- Son independientes: cada uno es un solo archivo con HTML, CSS y JS, sin build.

## Reglas
- No renombres, muevas ni borres archivos sin que se te pida.
- No añadas dependencias, frameworks, librerías, CDNs, build ni gestores de paquetes
  sin que se te pida. Cada página sigue siendo un solo archivo.
- Toca solo el archivo que pide la tarea.
- Haz cambios pequeños y de una sola cosa. No reformatees código que no cambias.
- Si añades o cambias un texto visible, ponlo en todos los idiomas de ese archivo.
- Trabaja siempre en una rama nueva, nunca directamente en `main`.
- Una PR por cambio. Título en español que diga qué cambia
  (p. ej. «Añade botón de volver en Pedir viaje»).
  En la descripción: qué cambia, en qué archivo y cómo probarlo.
- Para probar, abre el HTML en el navegador. No hay tests ni build.

## Seguridad (el repo es público)
- No subas claves, tokens, contraseñas ni archivos `.env`.
- No metas datos personales reales (nombres, teléfonos, correos, direcciones).
  Usa datos inventados como los que ya hay.
