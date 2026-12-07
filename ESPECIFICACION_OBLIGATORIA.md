# Especificación obligatoria — Red de bombeo Casa Guake

Estado: REQUISITOS APROBADOS POR INSTRUCCIÓN DEL USUARIO, no alternativas ni propuestas.
Fecha de consolidación: 7 de diciembre de 2026.
Alcance: nueva aplicación, desde cero. No reutilizar los visores anteriores ni asumir que sus coordenadas añadidas son correctas.

## 0. Jerarquía de fuentes y tratamiento de incertidumbres
- Instrucciones posteriores y correcciones explícitas del usuario prevalecen sobre el contenido de prototipos anteriores, y sobre textos de documentos que contradigan dichas correcciones.
- IFC Bombeo.ifc = base gráfica original de terreno, construcciones, cubiertas y marcas. No es una fuente confiable de dimensiones de obra. No deformar, reescalar, desplazar ni editar sus objetos al representar el proyecto. El recorte visual del terreno está permitido sin cambiar los objetos originales.
- Proyecto Guake.pdf, páginas 1 y 2 = referencia visual principal para ubicación relativa de los tanques, cabaña, paneles, calentador, presurizador, ducha y caja para bomba.
- Suesca sistema de agua V2.docx = diseño vigente para funcionamiento, componentes, materiales, razones de cambios frente a SGE y presupuesto de 10.574.000 COP. Suesca sistema de agua V1.pdf sirve solo de antecedente histórico.
- Instrucciones expresas en las capturas de corrección de 7 diciembre de 2026 tienen prioridad sobre leyendas contradictorias de V2.
- Marcar internamente datos inferidos / aproximados / documentados; no presentar una ubicación inventada como confirmada. No solicitar al usuario que repita datos ya entregados.
- No subir al repositorio público los PDFs, el IFC original ni archivos que contengan datos personales sin autorización específica.

## 1. Visualización y geometría del IFC
- GEO-01: Mantener orientación 3D correcta, eje vertical coherente y geometría sin siluetas negras, caras invertidas o edificios acostados.
- GEO-02: Mostrar el terreno del IFC pero RECORTADO a un entorno cercano al conjunto, como en la página 1 de Proyecto Guake.pdf. No presentar todo el sólido del terreno ni esconder el conjunto bajo la topografía.
- GEO-03: Conservar todos los edificios y los tanques visibles en la vista general, sin cortar el modelo por límites de cámara o clipping.
- GEO-04: Diferenciar visualmente terreno, muros, caras laterales, cubiertas, estructura y elementos nuevos mediante materiales, bordes e iluminación. Las distintas caras y el techo deben distinguirse a distancia.
- GEO-05: No reinterpretar las medidas gráficas como cotas de fabricación o construcción.
- GEO-06: Los dos paneles solares deben seguir las marcas del IFC y la posición indicada en Proyecto Guake.pdf. No crear una inclinación ni dirección arbitrarias; sin paneles torcidos.
- GEO-07: La primera vista debe presentar el conjunto completo, grande, centrado y sin textos que bloqueen el objeto.
- GEO-08: Al inspeccionar depósitos, cielo raso o casetas, habilitar ocultación temporal / sección de tapas y cubiertas sin borrar los objetos originales del IFC.

## 2. Controles: requerimiento crítico, no negociable
- NAV-01: Arrastrar en modo MOVER hacia arriba hace que el modelo avance hacia arriba en pantalla; a la derecha, hacia la derecha; análogamente abajo/izquierda. NO invertir ningún eje.
- NAV-02: En modo GIRAR, los gestos deben corresponder al movimiento visual solicitado, comprobados por desplazamiento proyectado de puntos de control, no solo por valor de propiedades de cámara.
- NAV-03: En PC: mouse para girar, botón Mover o gesto alternativo para desplazar, rueda para zoom hacia el cursor. En móvil: arrastre y gesto de dos dedos sin movimientos invertidos.
- NAV-04: El centro de enfoque debe poder desplazarse a CUALQUIER zona, incluida la posición de los tanques y los bloques extremos. El zoom no se limitará al centro inicial.
- NAV-05: Vistas general 3D, planta, perfil y volver al encuadre inicial, todas probadas.
- NAV-06: Sin recortes imprevistos, saltos de cámara, pérdidas de orientación ni pantalla vacía al cambiar vistas.
- NAV-07: Comportamiento consistente en PC y celular, sin confundir desplazamiento de cámara con traslado no autorizado del IFC.

## 3. Ubicaciones y componentes de la instalación
- LOC-A1: Tres tanques EXISTENTES de 1.000 L cada uno; incluir dos flotadores de alarma en un tanque (50 % y 15 %). La discrepancia antigua con 3.500 L queda anulada por el documento V2, salvo nueva decisión.
- LOC-A2: La denominación EXACTA es "Caja enterrada junto a la acometida de la cabaña". Ubicarla a nivel de terreno en la zona marcada "Caja para bomba" de Proyecto Guake.pdf, junto a la acometida de la PRIMERA cabaña; nunca detrás de los otros bloques. Mostrar filtro, bomba 24 V, hidrotanque 24 L, presostato de baja, retenciones, válvulas, bypass por gravedad, conexiones y registro/tapa. El DOCX V2 indica interior 1,00 × 0,60 × 0,55 m; no deducir el tamaño en IFC por medición del dibujo.
- LOC-A3: Dos paneles de 60 Wp sobre riel en la cubierta, siguiendo la marca exacta del IFC. Ubicación y orientación visual acordes con el PDF.
- LOC-A4: Depósito situado DEBAJO de los paneles; caja eléctrica alta en pared entre depósito y cocina. Mostrar controlador, dos baterías 12,8 V / 10 Ah, breakers, protector DC, piloto ámbar, rojo, sirena y módulo de aviso WiFi.
- LOC-A5: Llamarlo SIEMPRE "Presurizador de agua caliente", nunca "bomba de caliente". Ubicado en cielo raso de la sala de la primera cabaña, con base antivibración, bandeja de goteo, conexiones y registro 0,40 × 0,60 m.
- LOC-A6: Reductora en la línea de agua FRÍA antes del mezclador de la DUCHA de la primera cabaña, con manómetro; ajuste de diseño 22 psi.
- LOC-CAL: Calentador solar EXISTENTE, depósito atmosférico 150 L y su auxiliar según documentos. Alimentación fría con reductora de 15 psi, sin aplicar presión directa del circuito de 28–42 psi al depósito atmosférico.
- LOC-Z: Primera cabaña, cocineta/baño, bloques posteriores, lavadora y otros baños deben respetar la relación espacial del PDF guía y del IFC; no intercambiar zonas.
- LOC-DETALLE: Equipos reconocibles, tamaño visual comprensible, sección/corte y posibilidad de explorar piezas. No reemplazar todo por cubos sin identificación.

## 4. Tuberías y circuitos
- RED-01: Desde los tanques salen dos tuberías paralelas principales: fría por gravedad 3/4 pulgada hacia la caja de la bomba y jardín por gravedad 1/2 pulgada. VAN EN LA MISMA ZANJA; solo se dibujan separadas visualmente para distinguirlas. NO SE CRUZAN al salir ni en su recorrido.
- RED-02: La línea de jardín 1/2 se dibuja RECTA y clara. Acabar el tramo representado cerca de la primera cabaña, aproximadamente 2 m antes, con llave de jardín; NO agregar cruces innecesarios.
- RED-03: Incorporar además el servicio de 1–2 llaves PRESURIZADAS en la primera cabaña, diferenciadas de las llaves por gravedad. El número definitivo de otras llaves de jardín no se inventará: usar las ubicaciones explícitamente identificadas en las fuentes.
- RED-04: Desde la caja, red FRÍA PRESURIZADA a la primera cabaña y a los bloques posteriores. A los bloques posteriores irá ENTERRADA por terreno, con subidas directas verticales desde el suelo, sin serpentinas bajo los edificios.
- RED-05: Un ramal de 1/2 desde la caja sube al calentador y pasa por reductora de 15 psi.
- RED-06: El circuito CALIENTE llega EXCLUSIVAMENTE a la DUCHA y al LAVAPLATOS de la PRIMERA CABAÑA. No llevar caliente a bloques 2 y 3, a lavadora ni a otros aparatos. Esta decisión explícita anula el texto "otros aparatos" del documento V2.
- RED-07: La caliente baja del calentador por cubierta/cielo raso al presurizador y de allí se divide hacia esos dos consumos.
- RED-08: Conexiones diferenciadas visualmente para fría presurizada, fría por gravedad, caliente, electricidad y señal de alarma, sin ruido gráfico ni color como único identificador.
- RED-09: NO crear control, botón o animación de "flujo". La funcionalidad fue expresamente eliminada.

## 5. Interfaz y presentación
- UI-01: El 3D ocupa casi toda la pantalla en PC y celular. Controles compactos y apartados de la geometría.
- UI-02: NO poner textos descriptivos grandes, tarjetas de información ni leyendas extensas superpuestas sobre el 3D.
- UI-03: Desde lejos, solo nombres de los grupos esenciales; al acercarse aparecen detalles progresivamente. Esos rótulos no deben ocultar piezas ni acumularse unos sobre otros.
- UI-04: El panel lateral de piezas NO se reproduce: no resultó útil.
- UI-05: Fichas de piezas, despieces, explicación de cambios, funcionamiento, presupuesto y materiales irán DEBAJO del visor, en secciones legibles y accesibles; nunca en un lateral que estrecha el 3D.
- UI-06: Al seleccionar una pieza, ampliar de verdad la información (descripción, función, ubicación, características, relaciones y elementos de montaje); no repetir solo el nombre.
- UI-07: Calidad nítida y movimiento fluido. No aceptar modelo pixelado o lento como el ejemplo de CSA.
- UI-08: Evitar siluetas negras, terreno que tape la escena, objetos cortados, paneles torcidos, textos superpuestos y zoom restringido.
- UI-09: La PRIMERA ENTREGA es SOLAMENTE UN VISOR BASE del IFC, terreno recortado y navegación funcional; no mostrar presupuesto ni información hidráulica hasta que la geometría y movimientos estén probados.

## 6. Textos y datos de publicación posteriores
- TXT-01: A2: "Caja enterrada junto a la acometida de la cabaña".
- TXT-02: A5: "Presurizador de agua caliente".
- TXT-03: A6 usar EXACTAMENTE: "Mantiene la fría en 22 psi para que quede pareja con la caliente (unos 23 psi). Se calibra con el manómetro y la ducha abierta en la puesta en marcha."
- TXT-04: Agua caliente usar EXACTAMENTE: "Por decisión de diseño, el agua caliente solo llega a la ducha y al lavaplatos de la primera cabaña."
- TXT-05: GRD: "Va en la misma zanja de la tubería de 3/4 pulgada (se dibuja separada solo para que se vea)". No describirla como una zanja independiente.
- TXT-06: Eliminar lenguaje del chat como "según tu instrucción" o críticas sin utilidad como "el documento atribuye..." en la presentación final.
- TXT-07: Presentar el propósito de las modificaciones respecto de SGE, sin inventar que las verificaciones de obra ya ocurrieron. La redacción requerida por el usuario es texto de diseño; los ensayos técnicos se registrarán aparte.
- TXT-08: Presiones, configuración solar, alarma, justificación de los cambios y lista de materiales vendrán del documento V2, sin mezclar cifras de presupuestos anteriores.
- TXT-09: Presupuesto vigente para la futura sección de costos: COP $10.574.000 (no $10.575.000).
- TXT-10: No corregir silenciosamente el archivo fuente DOCX; los cambios expresos aplican al VISOR y a su documentación propia.

## 7. Entrega y repositorio
- PUB-01: Trabajar exclusivamente en https://github.com/handeress/Red-de-bombeo para el proyecto nuevo; NO modificar ni copiar el código de los visores fallidos de handeress/Bombeo u otros repositorios.
- PUB-02: No subir un nuevo visor defectuoso como entrega ni publicar una versión sin evidencia visual. Fallo de una prueba = bloqueo de entrega.
- PUB-03: Desarrollo por fases: primero IFC y navegación; luego circuitos/equipos; por último fichas y presupuesto.
- PUB-04: La primera entrega al usuario contiene solo acceso al visor funcionando. Las capturas, diagnósticos y resultados de pruebas quedan para control interno, a menos que el usuario pida revisarlos.
- PUB-05: No usar al usuario como banco de pruebas para errores que podemos detectar previamente. Si falta capacidad de probar WebGL o visualmente las escenas, reportar el bloqueo y NO declarar el visor listo.

## 8. Diferencias documentadas que NO deben convertirse en suposiciones
- El texto original del DOCX V2 permite "otros aparatos" calientes; se sustituye solo para el visor por la decisión posterior: ducha y lavaplatos de la primera cabaña.
- Los datos iniciales de volumen de almacenamiento incluían otra capacidad; se adopta 3 × 1.000 L para la versión V2.
- El número definitivo de todas las llaves de jardín a lo largo de la obra no está establecido por la corrección de la última captura; la misma zanja, el extremo cercano a la cabaña y las 1–2 presurizadas sí son obligatorios.
- Las cotas/posiciones visuales del PDF no equivalen a coordenadas topográficas certificadas. Prohibido generar precisión aparente con puntos ubicados por conjetura.
- Los resultados de presión (22/23 psi), autonomía y protección del bypass expresan el diseño documentado; el visor no debe afirmar que ya se midieron o ensayaron.
