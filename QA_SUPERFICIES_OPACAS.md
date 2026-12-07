# Control de calidad — superficies opacas y localizadores

Fecha: 2026-12-07.
Commit entregado: `fc3a82b2b2c833214ad772b7cc39f888e87a95e8`.

## Corrección

- Reemplazo del ordenado aproximado de triángulos por rasterización de profundidad por píxel (z-buffer) sobre Canvas 2D.
- Todas las caras IFC se pintan opacas, sin mezcla alfa. La cubierta, muros y terreno ocultan correctamente las superficies posteriores.
- Topografía uniforme sin tramado triangular en la vista 3D. Curvas de nivel solamente en planta.
- Geometría IFC original y recorte del terreno conservados.
- Se conservan los modos Girar, Mover, zoom al cursor, Planta, Perfil, 3D, Centrar y Terreno.
- Inicio de identificación de componentes A1 a A6, CAL, Z2 y Z3 mediante localizadores. Estas son referencias gráficas para la siguiente fase, no replanteos de obra; no se han modelado los circuitos hidráulicos todavía.

## Pruebas en navegador real

Motor: Chromium del entorno (headless), Playwright con `/usr/bin/chromium`, Canvas 2D. WebGL no es necesario.

Pantallas verificadas: móvil vertical 393×852, computador 1350×850, móvil horizontal 852×393.

Para las tres pantallas:
- El HTML se carga, geometría IFC de 5467 triángulos procesada, 0 errores JS.
- Acceso a Tanques, Cabaña y Bloques: sin falla ni pérdida del modelo.
- Vistas Planta, Perfil y 3D: capturas inspeccionadas.
- Mover 85 px hacia la derecha y 60 hacia arriba: el punto de control proyectado se desplaza exactamente en esos sentidos.
- Localizadores A1, A2, A3, A4, A5, A6, CAL, Z2 y Z3: botones operativos, sin errores JS.
- Después de un giro real del mouse y de detenerlo, dos capturas sucesivas tuvieron exactamente el mismo SHA256 (sin parpadeo por cambios espontáneos de la escena).

Prueba adicional móvil vertical: aumento del factor de zoom desde 7,15 a 12,86 al ampliarlo sobre el lienzo.

### Límites declarados

La prueba es sobre Chromium emulado en el entorno, no sobre el dispositivo Vivaldi del propietario; no afirmar validación física de Vivaldi.

No se certifican posiciones constructivas de nuevas piezas ni tuberías. Las referencias de componentes son el inicio de la fase de localización; los circuitos, aparatos nuevos, fichas y presupuesto continúan pendientes.

No se publicaron capturas ni el IFC original en el repositorio público.
