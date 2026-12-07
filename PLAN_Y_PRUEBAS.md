# Plan de ejecución y control de calidad — Red de bombeo

## Objetivo
Crear una experiencia 3D clara y rápida del sistema de agua de Casa Guake partiendo del IFC original y respetando todas las instrucciones de ESPECIFICACION_OBLIGATORIA.md. Esta vez la calidad se mide por pruebas reales y evidencias, no por la ejecución sin errores del código.

## Estructura de desarrollo
- Rama main: documentación y, solo después de aprobadas las pruebas, versión estable.
- Rama de desarrollo separada para cada fase. Los cambios no se publican en GitHub Pages de main antes de completar su control de calidad.
- No usar como punto de partida archivos HTML, rutas o coordenadas añadidas en prototipos fallidos.
- Inventario de geometría fuente, registro de correspondencia de cada objeto, matriz de requisitos y pruebas versionadas.
- Fuente pública de los datos de aplicación: sin documentos originales ni información personal.

## Puertas de calidad y fases

### Fase 0 — Preparación y control del entorno
1. Confirmar acceso al repositorio, integridad de IFC y lectura de PDFs y DOCX.
2. Preparar un renderizador comprobable en navegador real (WebGL si disponible; Canvas 2D como alternativa comprobada) y capturas automatizadas.
3. Ejecutar una prueba pequeña de render, ratón, táctil y captura.
4. Registrar plataforma, versión de navegador, tamaño de pantalla y errores de consola.
CONDICIÓN DE SALIDA: renderización real del IFC con capturas visibles, prueba de controles y ausencia de errores. Canvas 2D, comprobado con Chromium/Playwright, satisface esta condición para la primera entrega. Si falla, NO se publica.

### Fase 1 — Inventario y conversión fiel del IFC
1. Leer entidades y geometría del IFC; distinguir terreno, muros, cubiertas, tanques, marcas de paneles, depósitos y bloques.
2. Registrar ID/objeto, caja envolvente, posición, orientación y grupo visual.
3. Convertir a geometría de visualización manteniendo vértices y posiciones de cada elemento; revisar ejes y normales.
4. Separar superficie útil del terreno para recorte visual, sin editar el IFC.
5. Reproducir al lado las dos páginas de Proyecto Guake.pdf y comparar ubicación relativa.
PRUEBAS: misma cantidad de objetos y correspondencia, geometría sin reescalado, al menos vista planta + dos perspectivas, ausencia de piezas invertidas y partes negras.

### Fase 2 — Visor base SIN sistema de bombeo
1. Construir una escena con terreno recortado según guía; edificios enteros, techos y muros diferenciados.
2. Cámara inicial isométrica centrada en conjunto, tanques y bloques visibles en PC y celular.
3. Zoom al cursor/gesto táctil con desplazamiento libre al cambiar centro de enfoque.
4. Controles de giro y movimiento con dirección comprobada en ambos ejes. Vista 3D, planta, perfil y centrar.
5. Interfaz limpia: sin tarjetas grandes ni texto superpuesto.
PRUEBAS: QA-CAM-01 a QA-CAM-08, QA-IMG-01 a QA-IMG-09 y QA-MOB-01 a QA-MOB-04.
ENTREGA 1: ÚNICAMENTE EL VISOR BASE FUNCIONANDO. No agregar redes, piezas, presupuesto o informes.

### Fase 3 — Replanteo hidráulico y electricidad
1. Ubicar A1–A6 mediante correspondencia IFC + PDF, nunca por la ubicación errónea del visor antiguo.
2. Modelar caseta junto a la acometida de primera cabaña, paneles alineados con marca IFC y depósito eléctrico debajo.
3. Trazar 3/4 y 1/2 por la misma zanja, visualmente paralelas y sin cruces; jardín con punto final indicado.
4. Trazar fría enterrada hasta bloques posteriores, con subidas rectas, y caliente solo a dos puntos de primera cabaña.
5. Representar presurizador de caliente, reductora de ducha, protecciones y control de alarmas.
6. Añadir piezas legibles y posibilidad de vista seccionada de recintos.
PRUEBAS: comprobar una por una la geometría y conectividad de RED-01 a RED-09 y ubicaciones LOC-A1 a LOC-CAL; capturas cercanas y lejanas.

### Fase 4 — Detalle y consulta
1. Agregar niveles de detalle sin textos intrusivos.
2. Selección de componentes: detalles de función, conexiones y elementos internos.
3. Información debajo del modelo: fichas, cambios frente a SGE, funcionamiento, materiales y presupuesto del DOCX V2.
4. Reglas de precedencia textual: aplicar las frases exactas TXT-01 a TXT-06.
PRUEBAS: navegación, lectura en celular, valores revisados y ningún circuito caliente hacia Z2/Z3.

### Fase 5 — Verificación final y publicación
1. Ejecutar todas las pruebas automatizadas en navegador con WebGL.
2. Inspeccionar capturas reales a 100 % comparadas con referencia IFC/PDF; se revisan vista general, planta, perfil y zoom de cada equipo.
3. Repetir prueba visual de escritorio, móvil vertical y móvil horizontal, con controles táctiles.
4. Comparar con capturas de referencia (regresión visual) y revisar errores de consola/recursos.
5. Documentar resultados: aprobado, rechazado y evidencia. Todo requisito obligatorio debe estar aprobado; los bloqueos impiden publicar.
6. Solo entonces actualizar main, verificar archivo remoto y URL de Pages. Si Pages no está activado, informar que solo el código está subido.
ENTREGA 3: visor completo y publicado, sin pedirle al usuario que descubra errores básicos de funcionamiento.

## Pruebas mínimas que DEBEN ejecutarse

| Prueba | Acción medible | Resultado obligatorio |
|---|---|---|
| QA-ENV-01 | Abrir navegador real y ejecutar el renderizador elegido | Dibujos visibles en Canvas 2D o WebGL, sin errores de render; evidencia de captura |
| QA-CAM-01 | Arrastrar modo Mover 120 px derecha | Punto de referencia se desplaza a la derecha en píxeles de pantalla |
| QA-CAM-02 | Arrastrar modo Mover 120 px arriba | Punto de referencia se desplaza hacia arriba en pantalla |
| QA-CAM-03 | Arrastrar izquierda y abajo | Direcciones respectivas correctas |
| QA-CAM-04 | Girar izquierda, derecha, arriba y abajo con referencias 3D conocidas | Movimiento visual consistente con la interacción prevista, sin inversión |
| QA-CAM-05 | Zoom con cursor en tanque alejado del centro | Acerca a los tanques, no a la cabaña central |
| QA-CAM-06 | Zoom a bloque más lejano y desplazar sin reiniciar | Extremos visibles y centrables |
| QA-CAM-07 | Cambiar 3D / Planta / Perfil / Centrar | Cada vista muestra el conjunto sin cortes ni pantalla vacía |
| QA-CAM-08 | Giro y desplazamiento repetidos, sin recargar página | Cámara estable, sin salto ni pérdida de referencia |
| QA-IMG-01 | Captura inicial escritorio | Se ven terreno recortado, 3 tanques, 3 zonas y cubiertas diferenciadas |
| QA-IMG-02 | Captura inicial móvil | Modelo legible, completo y adecuadamente encuadrado |
| QA-IMG-03 | Comparar con páginas 1 y 2 de Proyecto Guake.pdf | Coincidencias de ubicación relativa de todos los componentes identificados |
| QA-IMG-04 | Zoom sobre paneles | Orientación alineada a marca IFC, sin torsión aparente |
| QA-IMG-05 | Zoom sobre caja A2 | Junto a acometida de primera cabaña; no trasladada a otros bloques |
| QA-IMG-06 | Sección de caseta/cielo raso | Equipos visibles, sin que una cubierta tape toda la escena |
| QA-IMG-07 | Revisar escena completa | Sin silueta negra ni terreno ocultando edificios/tanques |
| QA-IMG-08 | Revisar rótulos en varios zooms | No hay solapamientos que tapen piezas; etiquetas progresivas |
| QA-IMG-09 | Comparar con capturas base tras cada cambio | Sin regresiones visuales no previstas |
| QA-MOB-01 | Pantalla de 360–393 px de ancho, orientación vertical | Controles accesibles, 3D visible |
| QA-MOB-02 | Pantalla móvil horizontal | Vista ocupa mayor espacio y no corta herramientas |
| QA-MOB-03 | Gestos táctiles de uno y dos dedos | Giro/movimiento/zoom correctos |
| QA-MOB-04 | Recarga y navegación móvil | No falla ni pierde el visor |
| QA-RED-01 | Seguir conexiones desde A1 hasta A2 | 3/4 y 1/2 misma zanja, paralelas, sin cruces |
| QA-RED-02 | Seguir fría desde A2 a zonas posteriores | Por suelo y subida recta |
| QA-RED-03 | Seguir caliente a todas sus salidas | SOLO ducha y lavaplatos cabaña 1 |
| QA-RED-04 | Comprobar UI de animación | NO existe control/animación de flujo |
| QA-TXT-01 | Examinar fichas y búsquedas textuales | A2, A5, A6 y frase de decisión tal como se ordenó |
| QA-TXT-02 | Sumar presupuesto y contrastar V2 | $10.574.000, lista íntegra, sin mezcla de versiones |
| QA-PUB-01 | Leer archivos de main y abrir Pages | Versión publicada corresponde exactamente a versión probada |

## Instrumentos concretos
- Playwright para mover ratón, emular pantallas y gestos, tomar capturas y revisar errores; comparar screenshots con imágenes base. Referencia: https://playwright.dev/docs/test-snapshots y https://playwright.dev/docs/emulation
- Three.js u otro motor solo tras escoger controles que respeten las pruebas de dirección y zoom. Referencia: https://threejs.org/docs/pages/OrbitControls.html
- Exportación/conversión IFC por objeto, comprobación de caja envolvente, orientación de normales y cardinalidad.
- Capturas en varias posiciones y selección de piezas: las pruebas visuales no pueden sustituirse por un mensaje "sin errores de JavaScript".
- Lista de incidencias enlazada a requisito y a captura, corregida antes de liberar.

## Bloqueador ya comprobado (7 de diciembre de 2026)
El Chromium del entorno no pudo crear un contexto WebGL. Se resolvió el bloqueo de **comprobación visual**, no el de WebGL: la primera entrega se implementó en Canvas 2D, y pasó 32 pruebas con capturas reales en Chromium para escritorio y móvil. La representación y los controles de la primera entrega están comprobados en ese motor, no en el dispositivo físico del usuario. Cualquier futura sustitución del motor gráfico requerirá repetir las mismas pruebas.

## Política de entrega
CERO publicaciones no probadas. CERO sustituciones en main por ensayo y error. CERO preguntas redundantes al usuario. Los datos que aún no existen se anotan como no confirmados, sin fabricar geometría precisa.
