# Red de bombeo · Casa Guake

Visor interactivo de la propuesta del sistema hidráulico de Casa Guake en Suesca. Geometría del IFC conservada como base **gráfica**, sin usarla para medir.

## Aplicación

**[Abrir visor](https://handeress.github.io/Red-de-bombeo/)**

Fase 3: redes y equipos incorporados sobre el visor base, con circuitos distinguibles y secciones visuales de los equipos. Funciona en PC y móvil con Canvas 2D.

### Interacción
- Girar, Mover, zoom al cursor o pellizco táctil; Planta, Perfil, 3D y Centrar.
- Botones para activar/desactivar **Equipos, Fría, Jardín, Caliente, Eléctrica, Terreno y Edificios**.
- Seleccionar **A1–A6**, CAL, Z2 o Z3 para localizar un conjunto. Al seleccionar A2/A4/A5/A6 se ocultan temporalmente terreno, edificios y circuitos externos para mostrar el interior del equipo; **Centrar** restaura las capas.
- No se incluye ningún botón ni animación de flujo.

### Circuitos representados
- Tres tanques existentes (3 × 1.000 L), dos flotadores de alarma.
- Desde tanques a la caja: 3/4 por gravedad y 1/2 de jardín, paralelas **en la misma zanja**. Se dibujan separadas solo para poder distinguirlas. Llave de jardín cerca de la primera cabaña.
- Caja enterrada junto a acometida de la primera cabaña: bomba 24 V, tanque hidroneumático, filtro, control de presión, bypass y válvulas, mostrados en corte gráfico.
- Fría presurizada hacia la primera cabaña y bloques 2/3, con recorrido por terreno y subidas directas.
- Derivación fría a calentador existente con reductora de 15 psi.
- Caliente únicamente a la ducha y al lavaplatos de la **primera cabaña**, pasando por el presurizador A5 en cielo raso.
- Dos paneles existentes marcados en el IFC (sin duplicarlos), controlador, baterías, protecciones y señalización de alarma en depósito A4; cableado y señales en capa eléctrica.

**Nota:** las tuberías enterradas se representan próximas a la superficie para facilitar la lectura. Sus posiciones, longitudes y secciones de visualización son esquemáticas, NO constituyen un plano de obra. Las dimensiones del IFC no son confiables para construcción.

### Documentación
- [Especificación obligatoria](ESPECIFICACION_OBLIGATORIA.md)
- [Plan de trabajo](PLAN_Y_PRUEBAS.md)
- [Control de calidad de esta fase](QA_INSTALACIONES_FASE3.md)

Los archivos originales IFC, PDF y DOCX no se publican en el repositorio. La siguiente etapa incorporará fichas técnicas detalladas, información de componentes, justificaciones frente a SGE y presupuesto debajo del 3D.
