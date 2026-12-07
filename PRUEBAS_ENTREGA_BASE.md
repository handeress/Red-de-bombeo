# Entrega 1 — Pruebas ejecutadas en navegador

Fecha: 7 de diciembre de 2026.

**Alcance:** únicamente visor base de la geometría IFC y navegación. No se han incorporado bombas, tuberías, paneles nuevos ni fichas.

## Resultado
- 32 comprobaciones aprobadas; 0 rechazadas.
- Archivo evaluado: `index.html` (contenido exacto de la versión fuente).
- Navegador: Chromium 144 en modo sin interfaz, renderizando mediante Canvas 2D.
- Pantallas: escritorio 1365 × 768; móvil vertical 393 × 852; móvil horizontal 852 × 393.
- Conversión: 62 objetos del IFC de referencia conservados; terreno recortado visualmente y eliminadas de su vista las caras inferiores del bloque topográfico.
- Referencia de contraste: `Proyecto Guake.pdf`, páginas 1 y 2.

## Pruebas funcionales aprobadas

| Grupo | Resultado |
|---|---|
| Escena inicial y ausencia de errores de JavaScript | OK en las tres pantallas |
| Renderización con geometría y superficies de color distinguibles | OK |
| Tiempo por dibujo en Chromium de pruebas | Entre 12 y 32 ms aproximadamente (no predice rendimiento en todos los celulares) |
| Mover arriba, abajo, izquierda y derecha | Desplazamiento proyectado de ±120 px en la dirección correcta |
| Arrastre con ratón en modo Mover | 132 px a la derecha y 105 px hacia arriba produjeron el mismo movimiento visual |
| Girar arriba, abajo, izquierda y derecha | Landmark cercano se desplazó conforme a la dirección del gesto |
| Girar con ratón hacia arriba | Confirmación por cambio proyectado del landmark |
| Zoom hacia un punto alejado (tanques) | Desviación del punto anclado cercana a 0 px |
| Centrar al pulsar Tanques, Cabaña y Bloques | Centro del visor a menos de 2 px del objetivo |
| Vista 3D, planta, perfil | Escena cargada y encuadrada |
| Móvil: ancho real de pantalla, sin cortes ni desbordamientos | OK tras corregir primer fallo |
| Móvil: arrastre con un dedo y zoom con dos dedos | OK en ambas orientaciones |

## Técnica de validación y límites

La instalación de Chromium del entorno no permite abrir WebGL. En lugar de publicar un visor WebGL sin verlo, la primera entrega usa un renderizador **Canvas 2D sin dependencias externas**. Se verificó con capturas reales usando Chromium y Playwright, cargando los bytes exactos del archivo HTML en el documento de pruebas. Las políticas locales del navegador bloquean la navegación a localhost, por lo que la prueba no fue sobre GitHub Pages.

**Aún pendiente:** prueba física en Vivaldi Android y confirmación del sitio público Pages si el propietario no lo ha activado.

Las fases posteriores (circuitos, piezas, fichas y presupuesto) están pendientes y deberán superar sus propias pruebas antes de publicarse.
