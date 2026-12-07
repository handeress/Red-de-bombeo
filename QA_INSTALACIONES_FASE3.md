# Fase 3 — Control de calidad de instalaciones

Fecha: 2026-12-07. Estado: controles de código, geometría y navegación aprobados en Chromium. **No certifica validación física en Vivaldi Android ni diseño para construir.**

## Pruebas
- 71 aserciones de integridad, topología de circuitos, coordenadas, colores y controles (PC/móvil).
- 33 verificaciones adicionales en Chromium para PC 1350×850, móvil vertical 393×852 y móvil horizontal 852×393: controles, vistas, localizadores, encuadre, estabilidad de imagen.
- No hubo errores JavaScript durante las pruebas. Dos capturas tras estabilizar el movimiento fueron idénticas en cada vista probada.
- Se conservó sin cambios el bloque binario de geometría IFC de 5.467 triángulos.
- Se incorporaron 3.964 triángulos esquemáticos nuevos repartidos en 12 conjuntos/circuitos, con colores válidos y renderizado opaco por profundidad.

## Requisitos verificables
- 3/4 y 1/2 desde tanques en una misma zanja: trazas paralelas, en planta rectas y sin cruces. Extremo de jardín representado a aproximadamente 2 m de la cabaña y con llave.
- Tuberías frías desde caja A2 a primera cabaña y dos bloques posteriores, con subidas directas.
- Red caliente limitada exclusivamente a DUCHA_1 y LAVAPLATOS_1, sin ninguna salida modelada hacia bloques posteriores.
- Paneles A3 NO duplicados: se emplean las marcas que ya contiene el IFC.
- A2 representada frente a primera cabaña, junto a la acometida según guía PDF; interior de la caja, equipos y bypass en representación gráfica.
- A4, A5, A6 inspeccionables aisladamente, sin superficies que tapen los equipos; el botón Centrar restaura las capas.
- Circuito eléctrico y de alarma independiente, inicialmente oculto para legibilidad.
- Sin animación de flujo y sin panel lateral de información sobre el 3D.

## Alcance y precauciones
- Fuentes: Bombeo.ifc, Proyecto Guake.pdf (guía visual), Suesca sistema de agua V2.docx y las correcciones posteriores del propietario.
- La topografía sirve de referencia gráfica. Las redes enterradas se muestran elevadas visualmente para distinguirse. **No son cotas de instalación.**
- Los equipos añadidos son modelos simplificados de su función; aún no representan marcas, ubicaciones medidas o conexiones constructivas certificadas.
- Las ubicaciones de nuevas piezas se ajustan gráficamente a las referencias del PDF, sin extrapolar coordenadas topográficas reales.
- Quedan para la fase 4 las fichas, la explicación completa de cambios frente a SGE, materiales y presupuesto de COP 10.574.000.

## Pruebas en dispositivo
El visor se probó en Chromium automatizado; no existe prueba física de Vivaldi Android. Cualquier incidencia observada en un dispositivo real debe tratarse como regresión a investigar sin cambiar geometría original.
