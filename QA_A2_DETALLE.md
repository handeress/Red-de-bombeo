# Control de calidad — Inspección técnica de caja A2

**Fecha:** 12 de diciembre de 2026  
**Archivo probado:** `index.html`  
**SHA-256 del HTML publicado en esta rama:** `ea56b393fbf5e29e4381b26e6e403e9711fa03697cebe10ca4945dfbac60fe69`  
**Blob Git:** `4be8593de3d2b2c3f1a680286b845b2752a910bd`

## Propósito y alcance
El proyecto conserva la vista gráfica original del IFC. Se añade una **vista de inspección separada para A2** en vez de aumentar la escena general hasta que los equipos desaparezcan del encuadre. El recinto se presenta con la tapa retirada y una pared seccionada; NO constituye plano de fabricación ni de obra.

Fuente de la caja: `Suesca sistema de agua V2.docx`, que define interior propuesto de 1,00 × 0,60 × 0,55 m. La ubicación relativa de A2 procede de la guía `Proyecto Guake.pdf`. No se han utilizado medidas deducidas del IFC.

## Piezas identificables
Motor y cabezal de bomba de diafragma 24 V (tipo Shurflo 2088), hidrotanque horizontal de 24 L, filtro tipo Y, entrada y llave de aislamiento, colector de salida, retención, presostato de baja, manómetro, bypass por gravedad y drenaje. Conexiones representadas con geometría individual y colores diferenciados.

Los modelos de aparatos son representativos, no archivos CAD de fabricantes. Las referencias exactas y la compatibilidad física en la caja requieren verificación cuando se seleccionen los equipos definitivos. Los valores 28/42 psi son los **objetivos del documento de diseño**; no se atribuyen como ajustes de fábrica de una referencia determinada.

## Pruebas realizadas
- Chromium 144 con renderización Canvas 2D real, no solo validación sintáctica.
- Tres tamaños de pantalla: 1400 × 900 (PC), 393 × 852 (móvil vertical), 852 × 393 (horizontal).
- Vista de inspección A2 con **5.252 triángulos** agrupados en **14 conjuntos geométricos**.
- 10 componentes seleccionables por nombre; clic en la geometría real del hidrotanque comprobado en pantalla.
- Gesto táctil comprobado en Chromium móvil emulado, DPR 2: al tocar el hidrotanque se abre la ficha correspondiente.
- Botones de planta, perfil, 3D, reencuadre, regresar al conjunto y repetición de acceso A2 validados.
- Control `Mover`: desplazamiento del punto proyectado de +90 px en X y –55 px en Y, coincidiendo con el gesto.
- Capturas consecutivas estáticas idénticas tras estabilizar la cámara (sin cambios espurios de fotograma).
- Cero errores JavaScript en las tres configuraciones.
- Mediana de ocho fotogramas en Chromium móvil emulado DPR2: aproximadamente 15–20 ms en la comprobación realizada. **No equivale a una prueba de rendimiento físico en Vivaldi Android.**

## Conservación de fuente y prohibiciones
- Los bloques comprimidos `MODEL_DATA` (5.467 triángulos IFC) y `SYSTEM_DATA` (3.964 triángulos anteriores) son **idénticos** a los de la versión previa; ni escala ni vértices del IFC fueron modificados.
- No se añadió botón ni animación de flujo.
- Vista general más limpia: circuitos inicialmente ocultos, activables por separado.
- Fichas y explicaciones **debajo** del 3D, nunca en paneles que tapen los equipos.
- No se publican los documentos IFC, PDF o DOCX originales.

## Límites y próximas comprobaciones
La caja A2 es el **primer conjunto reconstruido con detalle**. Las representaciones de A4, A5, A6 y otras instalaciones todavía necesitan un modelado comparable. El recorrido de tuberías general conserva su condición esquemática. La posición exacta del recinto, dimensiones de equipos adquiridos, distancias de mantenimiento, pendiente del drenaje, presión efectiva y capacidad del bypass no han sido verificadas en obra.

**Criterio de publicación:** no afirmar que la ingeniería hidráulica está aprobada; aprobar únicamente la calidad de representación y navegación de esta primera inspección A2.
